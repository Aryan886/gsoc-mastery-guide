# 6 · Loans deep dive

Loans are Fineract's most complex and most actively developed area (four modules: `fineract-loan`, `fineract-progressive-loan`, `fineract-working-capital-loan`, `fineract-loan-origination`). Mastering this chapter is what gets you trusted with real work.

## The three objects that define a loan
```mermaid
classDiagram
    class Loan {
        status : LoanStatus
        loanProduct
        loanRepaymentScheduleDetail (terms)
        transactionProcessingStrategyCode
        @Version version
    }
    class LoanRepaymentScheduleInstallment {
        installmentNumber, fromDate, dueDate
        principal / interest / fee / penalty : due, paid, waived, written off
        obligationsMet
    }
    class LoanTransaction {
        typeOf : LoanTransactionType
        transactionDate, amount
        principalPortion, interestPortion, feeChargesPortion, penaltyChargesPortion
        reversed
    }
    Loan "1" --> "*" LoanRepaymentScheduleInstallment : schedule (the plan)
    Loan "1" --> "*" LoanTransaction : history (what happened)
    LoanTransaction "1" --> "*" LoanTransactionToRepaymentScheduleMapping : allocated to
```

- **Schedule** = the *plan* (`LoanRepaymentScheduleInstallment`, `fineract-loan/.../loanaccount/domain/`).
- **Transactions** = the *facts* (`LoanTransaction`), each split into principal/interest/fee/penalty portions.
- **Mappings** link each transaction to the installments it paid.

The core invariant: **replaying all non-reversed transactions in chronological order against a freshly generated schedule must reproduce the current state.** Backdated transactions, reversals and adjustments are implemented exactly that way (`reprocessLoanTransactions`, `ReprocessLoanTransactionsServiceImpl`).

## Lifecycle — `LoanStatus`
```mermaid
stateDiagram-v2
    [*] --> SUBMITTED_AND_PENDING_APPROVAL: submit (100)
    SUBMITTED_AND_PENDING_APPROVAL --> APPROVED: approve (200)
    SUBMITTED_AND_PENDING_APPROVAL --> REJECTED: reject (500)
    SUBMITTED_AND_PENDING_APPROVAL --> WITHDRAWN_BY_CLIENT: withdraw (400)
    APPROVED --> SUBMITTED_AND_PENDING_APPROVAL: undo approval
    APPROVED --> ACTIVE: disburse (300)
    ACTIVE --> APPROVED: undo disbursal
    ACTIVE --> CLOSED_OBLIGATIONS_MET: fully repaid (600)
    ACTIVE --> CLOSED_WRITTEN_OFF: write-off (601)
    ACTIVE --> CLOSED_RESCHEDULE_OUTSTANDING_AMOUNT: close as rescheduled (602)
    ACTIVE --> OVERPAID: paid more than owed (700)
    OVERPAID --> CLOSED_OBLIGATIONS_MET: credit balance refund
```
Plus `TRANSFER_IN_PROGRESS (303)` / `TRANSFER_ON_HOLD (304)` for client transfers between offices. Each arrow is a command (`?command=approve`, `disburse`, `undodisbursal`, …) with its own validator, permission and events.

## Transaction types
`LoanTransactionType` has 50+ values. Group them mentally:

| Group | Types |
|---|---|
| Money out | `DISBURSEMENT`, `REFUND`, `CREDIT_BALANCE_REFUND`, `LOAN_WITHDRAWAL` |
| Money in | `REPAYMENT`, `DOWN_PAYMENT`, `REPAYMENT_AT_DISBURSEMENT`, `RECOVERY_REPAYMENT`, `CHARGE_PAYMENT`, `MERCHANT_ISSUED_REFUND`, `PAYOUT_REFUND`, `GOODWILL_CREDIT`, `INTEREST_PAYMENT_WAIVER`, `CHARGEBACK` |
| Non-cash adjustments | `WAIVE_INTEREST`, `WAIVE_CHARGES`, `CHARGE_ADJUSTMENT`, `CHARGE_REFUND`, `INTEREST_REFUND`, `WRITEOFF`, `CHARGE_OFF` |
| Accounting-only | `ACCRUAL`, `ACCRUAL_ADJUSTMENT`, `ACCRUAL_ACTIVITY`, `INCOME_POSTING`, `*_AMORTIZATION` (capitalized income, buy-down fee, discount fee, deferred charge) |
| Restructuring | `REAGE`, `REAMORTIZE`, `CONTRACT_TERMINATION` |
| Transfers | `INITIATE_TRANSFER`, `APPROVE_TRANSFER`, `WITHDRAW_TRANSFER`, `REJECT_TRANSFER` |

Each type answers three questions you should look up when touching it: *does it change the outstanding balance? how is it allocated? what journal entries does it post?*

## Schedule generation: cumulative vs progressive
`LoanScheduleType`: `CUMULATIVE(1)` and `PROGRESSIVE(2)`.

### Cumulative (the original engine)
`fineract-loan/.../loanschedule/domain/`: `AbstractCumulativeLoanScheduleGenerator`, `CumulativeDecliningBalanceInterestLoanScheduleGenerator`, `CumulativeFlatInterestLoanScheduleGenerator`, chosen by `LoanScheduleGeneratorFactory`. Dates come from `DefaultScheduledDateGenerator` (frequency, holidays, working days, meeting calendars). It computes the whole schedule from the terms, period by period. Interest recalculation is layered on top.

### Progressive (the new engine)
`fineract-progressive-loan`: `ProgressiveLoanScheduleGenerator` plus an **EMI calculator** (`EMICalculator` interface, `ProgressiveEMICalculator`) that maintains a `ProgressiveLoanInterestScheduleModel` of repayment periods and interest periods (`InterestPeriod`). Operations are incremental — `addDisbursement`, `creditPrincipal`, `creditInterest`, `applyInterestPause`, `updateModelRepaymentPeriodsDuringReAmortization`, `getOutstandingAmountsTillDate` — so the model reacts to events (payments, rate changes, pauses, re-amortization) instead of being regenerated from scratch.

Rules to remember:

- **Progressive loans must use the advanced payment allocation strategy** (enforced in `LoanApplicationValidator`).
- New features (re-ageing, re-amortization, interest pauses, backdated interest-rate changes, capitalized income, buy-down fees, contract termination) are mostly progressive-only — read their specs in `fineract-doc/src/docs/en/chapters/features/`.
- There's an embeddable schedule generator module (`fineract-progressive-loan-embeddable-schedule-generator`) so external systems can compute schedules identically.

## Payment allocation: transaction processors
When a payment arrives, a **transaction processor** decides which installments and which buckets (penalty, fee, interest, principal) it pays. The loan stores a `transactionProcessingStrategyCode`. Implementations live in `.../loanaccount/domain/transactionprocessor/impl/` and extend `AbstractLoanRepaymentScheduleTransactionProcessor`:

| Code | Idea |
|---|---|
| `mifos-standard-strategy` | Fineract's classic order (penalties, fees, interest, principal per installment) |
| `heavensfamily-strategy`, `creocore-strategy`, `rbi-india-strategy` | institution/regulator-specific orders |
| `early-repayment-strategy` | how payments in advance are applied |
| `principal-interest-penalties-fees-order-strategy`, `interest-principal-penalties-fees-order-strategy` | fixed bucket orders |
| `due-penalty-fee-interest-principal-in-advance-principal-penalty-fee-interest-strategy` (and the other "due … in advance …" one) | different order for due vs in-advance amounts |
| `advanced-payment-allocation-strategy` | **configurable** rules per transaction type (in `fineract-progressive-loan`: `AdvancedPaymentScheduleTransactionProcessor`) |

The abstract processor distinguishes **late**, **on-time** and **in-advance** payments (`handleTransactionThatIsALateRepaymentOfInstallment`, `...OnTimePaymentOfInstallment`, `...PaymentInAdvanceOfInstallment`), handles refunds and charge payments, and exposes two entry points: `processLatestTransaction` (fast path: a new transaction at the end) and `reprocessLoanTransactions` (replay everything — needed for backdated or reversed transactions).

### Advanced payment allocation
From `advanced-payment-allocation.adoc`:

- Rules configured **per transaction type** (repayment, goodwill credit, payout refund, merchant refund, charge adjustment…) with a mandatory `DEFAULT` fallback.
- Installment-level priority: **past due** (oldest first) → **due** → **future** (next-installment-first, last-installment-first, or **re-amortization** across future installments).
- Bucket-level priority: penalty/fee/interest/principal in any configured order, e.g. *past due penalty, past due fee, past due principal, past due interest, due penalty, …, in advance interest*.
- Transactions **and charges** are reprocessed in chronological order.

## Interest recalculation (cumulative loans)
With `isInterestRecalculationEnabled`, interest is recomputed from actual payment dates:

- **Rest frequency**: how often the outstanding balance is re-evaluated (daily, weekly, monthly, same as repayment).
- **Compounding**: none, interest, fee, interest + fee — and its frequency.
- **Pre-closure strategy** and **reschedule strategy** (reduce EMI, reduce number of installments, reschedule next repayments).
- A COB step (`LoanInterestRecalculationCOBBusinessStep`) and jobs keep overdue loans' interest current.

## Charges on loans
`LoanCharge` with charge time types (disbursement, specified due date, installment fee, overdue installment, tranche disbursement…) and calculation types (flat, % of amount, % of amount + interest, % of interest, % of disbursement). Overdue penalties are applied by the COB step `ApplyChargeToOverdueLoansBusinessStep`. Charges can be waived, adjusted, refunded, and taxed (`fineract-tax`).

## Delinquency, charge-off, write-off
- **Delinquency**: COB steps `SetLoanDelinquencyTagsBusinessStep` and `UpdateLoanArrearsAgingBusinessStep` classify loans into configured delinquency ranges; delinquency can be paused (`pause-delinquency.adoc`).
- **Charge-off** (`CHARGE_OFF`): accounting recognition of loss, loan stays open; later payments are recoveries.
- **Write-off** (`WRITEOFF`): closes the loan as `CLOSED_WRITTEN_OFF`; later money is a `RECOVERY_REPAYMENT`.

## Restructuring
- **Reschedule** (loan reschedule requests): change dates/terms; the old loan may close as rescheduled.
- **Re-ageing** (settlement plan): regenerate installments from outstanding principal (progressive).
- **Re-amortization**: spread overdue amounts across remaining installments (progressive).
- **Top-up**: a new loan that pays off an existing one at disbursement (validated in disbursement).

## Locking and concurrency
`Loan` has a `@Version` column (optimistic locking). During Close of Business, loans are soft/hard-locked in `m_loan_account_locks`; real-time writes on a hard-locked loan get **HTTP 409** (see [COB](cob-events.md)).

## How to study this area
1. Create a loan product and loan in the demo/your local instance, disburse, repay early, repay late, reverse a payment. Watch the schedule and transactions after each step.
2. Read the matching integration tests (`integration-tests/.../client/feign/`, base `FeignLoanTestBase`) and Cucumber features (`fineract-e2e-tests-runner/src/test/resources/features`) — they encode expected schedules line by line.
3. Read one feature spec end to end (start with `downpayment.adoc`, then `re-amortization.adoc`, then `re-ageing.adoc`).
4. Only then read `AdvancedPaymentScheduleTransactionProcessor`.

## Check yourself
- [ ] Why does a backdated repayment require replaying *all* later transactions?
- [ ] A progressive loan is created with `mifos-standard-strategy`. What happens and where is it enforced?
- [ ] With advanced allocation `past due → due → future(next installment)` and bucket order `penalty, fee, interest, principal`, allocate a payment of 1,500 against: installment 1 (overdue) penalty 20 + interest 100 + principal 900; installment 2 (due today) interest 90 + principal 910.
- [ ] Difference between charge-off and write-off, in status and in accounting.
- [ ] Which COB business steps touch a loan that is 31 days overdue?
