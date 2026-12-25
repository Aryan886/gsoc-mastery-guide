# 7 · Accounting engine

Fineract is not just a loan tracker — it keeps a **general ledger**. Every portfolio event can post balanced journal entries. If you change how a transaction is split, you change the institution's books. Recap the theory in [Finance 101](finance-101.md#double-entry-bookkeeping) first.

## Building blocks (`fineract-accounting`, `fineract-core/.../accounting`)

| Concept | Class / package | Meaning |
|---|---|---|
| GL account | `GLAccount`, `GLAccountType` (`ASSET`, `LIABILITY`, `EQUITY`, `INCOME`, `EXPENSE`) | the chart of accounts; *header* accounts group *detail* accounts |
| Journal entry | `JournalEntry` (`journalentry/domain`) | one debit or credit line; entries for one event share a transaction id and must balance |
| Accounting rule type | `AccountingRuleType`: `NONE`, `CASH_BASED`, `ACCRUAL_PERIODIC`, `ACCRUAL_UPFRONT` | chosen per **product** |
| Product → GL mapping | `ProductToGLAccountMapping` (`producttoaccountmapping`) | for each product, which GL account plays each role |
| Account roles | `AccountingConstants.CashAccountsForLoan`, `AccrualAccountsForLoan`, savings/shares equivalents | e.g. `FUND_SOURCE`, `LOAN_PORTFOLIO`, `INTEREST_ON_LOANS`, `INCOME_FROM_FEES`, `INCOME_FROM_PENALTIES`, `LOSSES_WRITTEN_OFF`, `OVERPAYMENT`, `INCOME_FROM_RECOVERY`, `INTEREST_RECEIVABLE`, `FEES_RECEIVABLE`, `CHARGE_OFF_EXPENSE`, `GOODWILL_CREDIT`, `TRANSFERS_SUSPENSE`, … |
| Advanced mappings | payment type → fund source; charge → income account; charge-off/write-off reason → expense account | let one product post to different accounts depending on context |
| Financial activity accounts | `FinancialActivityAccount` | system-wide roles (asset transfer, liability transfer, cash at main vault, cash at teller, opening balances contra) |
| Closures | `GLClosure` (`closure`) | lock a period per office: no entries before the closure date |
| Accruals, provisioning, trial balance, retained earnings | `accrual`, `provisioning`, `trialbalance`, `retainedearning` | period-end processes |

## How a loan transaction becomes journal entries
```mermaid
flowchart LR
    T[LoanTransaction saved] --> P[LoanJournalEntryPoster.postJournalEntriesForLoanTransaction]
    P --> F[AccountingProcessorForLoanFactory<br/>picks by product's AccountingRuleType]
    F --> C[CashBasedAccountingProcessorForLoan]
    F --> A[AccrualBasedAccountingProcessorForLoan]
    C & A --> H[AccountingProcessorHelper<br/>resolve GL accounts via product mappings]
    H --> J[(acc_gl_journal_entry)]
```

Inside `CashBasedAccountingProcessorForLoan` there's one method per transaction family — `createJournalEntriesForDisbursements`, `createJournalEntriesForRepayments`, write-offs, refunds, charge-offs, etc. Each splits the transaction's portions into lines. For a cash-based repayment of 1,066.19 (946.19 principal + 120 interest):

| GL role | Debit | Credit |
|---|---|---|
| `FUND_SOURCE` (or the payment type's mapped account) | 1,066.19 | |
| `LOAN_PORTFOLIO` | | 946.19 |
| `INTEREST_ON_LOANS` | | 120.00 |

Under **accrual** accounting, interest was already recognised by an accrual entry (Dr `INTEREST_RECEIVABLE` / Cr `INTEREST_ON_LOANS`), so the repayment credits `INTEREST_RECEIVABLE` instead of income.

## Where accruals come from
- Periodic accrual entries are produced by Close of Business steps (`AddPeriodicAccrualEntriesBusinessStep`, `AccrualActivityPostingBusinessStep`) and jobs.
- `loanAccrualsProcessingService.reprocessExistingAccruals(loan, ...)` is called after operations that change the schedule (you saw it in disbursement) — because changing the plan changes what should have been accrued.
- Amortization types (`CAPITALIZED_INCOME_AMORTIZATION`, `BUY_DOWN_FEE_AMORTIZATION`, `DEFERRED_CHARGE_AMORTIZATION`, discount fee) recognise income over time from a `DEFERRED_INCOME_LIABILITY`.

## Reversals
Fineract never deletes journal entries; reversing a transaction posts **opposite entries** (and marks the originals reversed). Reprocessing a loan after a backdated transaction can reverse and re-post many entries. Bugs here show up as an unbalanced trial balance or duplicate entries — which is why integration tests assert journal entries explicitly.

## Things to check in any loan/savings change
- [ ] Does the change alter a transaction's **portions**? Then entries change.
- [ ] Does it work for **cash and accrual** products? (Often only one path is tested.)
- [ ] Does it respect **GL closures** (no entries before a closed date)?
- [ ] Does it post to **mapped** accounts (payment type, charge, reason codes) rather than defaults?
- [ ] Does a reversal produce exact opposite entries?

## Check yourself
- [ ] Write the accrual-accounting entries for disbursement, month-end accrual, repayment and write-off of the same loan.
- [ ] Why does Fineract need `TRANSFERS_SUSPENSE` and `OVERPAYMENT` roles?
- [ ] A backdated repayment is posted before a GL closure date. What should happen?
