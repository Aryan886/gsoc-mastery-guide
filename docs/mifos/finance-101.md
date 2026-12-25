# 1 · Money & finance from zero

You can't review a change to a loan schedule if you can't compute one. This chapter teaches the arithmetic Fineract implements, with worked numbers you should reproduce by hand once.

## Money is not a float

`0.1 + 0.2 == 0.30000000000000004` in binary floating point. Money must be exact decimal with an explicit **scale** (digits after the point) and **rounding mode**.

- Java: `BigDecimal` with a `MathContext`. Fineract wraps it in `Money` (`fineract-core/.../organisation/monetary/domain/Money.java`): a `BigDecimal` amount plus a currency, scaled to the currency's decimal places using the tenant's rounding mode (`MoneyHelper`).
- Database: `DECIMAL(19,6)` style columns.
- Rounding modes matter: `HALF_EVEN` (banker's rounding) vs `HALF_UP` change totals over thousands of installments. Fineract's rounding mode is a tenant-level configuration, which is why unit tests touching `Money` must initialise it (`MoneyHelper.initializeTenantRoundingMode`).
- **Currency "in multiples of"**: some currencies are repaid in multiples (e.g. of 100), so installments are rounded to that and the residue lands on the last installment.

!!! example "Rounding residue"
    Split 100.00 into 3 installments: 33.33 + 33.33 + 33.34. Someone must absorb the cent. Fineract usually adjusts the **last** installment. Bugs in "who absorbs the residue" are real and frequent.

## Interest: the core idea
Interest is the price of using money over time: **interest = balance × rate × time**.

- **Nominal annual rate** (e.g. 12% p.a.) → periodic rate for monthly repayments = 12% / 12 = 1%.
- **Day-count convention** decides "time": *Actual/365*, *Actual/360*, *30/360*, *Actual/Actual*. With Actual/365, a 31-day month on 12,000 at 12% accrues 12,000 × 0.12 × 31/365 = **122.30**, a 30-day month 118.36. Fineract product settings: *days in year* and *days in month* types.

### Flat vs declining balance
**Flat**: interest is computed on the *original* principal for the whole term.

> 12,000 for 12 months at 12% flat → interest = 12,000 × 12% × 1 = **1,440**. Each installment = 1,000 principal + 120 interest = **1,120**.

**Declining balance**: interest each period is on the *outstanding* principal.

> Same loan, declining, equal installments (below) → total interest **≈ 794.23**.

The flat loan's true cost is about **21.5% per year**, not 12% — the effective rate of a flat loan is roughly double the quoted one, because you pay interest on money you've already returned. This is why regulators push lenders to disclose effective rates, and why Fineract supports both methods.

## Amortization: building a schedule
### Equal installments (EMI / annuity)
Each installment is the same amount; its interest share falls and its principal share rises over time.

$$ EMI = P \cdot \frac{r(1+r)^n}{(1+r)^n - 1} $$

With \(P = 12000\), \(r = 0.01\), \(n = 12\): **EMI = 1,066.19**

| # | Opening balance | Interest (1%) | Principal | Closing balance |
|---|---|---|---|---|
| 1 | 12,000.00 | 120.00 | 946.19 | 11,053.81 |
| 2 | 11,053.81 | 110.54 | 955.65 | 10,098.16 |
| 3 | 10,098.16 | 100.98 | 965.21 | 9,132.95 |
| … | … | … | … | … |
| 12 | … | … | … | 0.00 (last row absorbs rounding) |

### Equal principal
Principal portion fixed (12,000 / 12 = 1,000); installment = 1,000 + interest on the balance, so installments **shrink**: 1,120, 1,110, 1,100, …

Fineract calls these the **amortization type**: *equal installments* vs *equal principal*.

## Schedule shape modifiers (each is a Fineract product setting)
- **Repayment frequency**: days/weeks/months, "every N". Fineract also has semi-monthly and specific monthly due-date strategies.
- **Grace periods**: *grace on principal* (pay interest only for k periods), *grace on interest payment* (interest still accrues but is paid later), *grace on interest charged* (no interest for k periods).
- **Interest-free / moratorium** periods.
- **Down payment**: a part of the disbursement repaid immediately.
- **Balloon / fixed EMI** amounts and multi-tranche disbursement (disbursing in parts, each changing the schedule).

## What happens when reality differs from the schedule
A schedule is a *plan*. Real payments arrive early, late, partial or extra. Three mechanisms handle that:

1. **Allocation order** — a payment of 500 against an installment owing penalty 20, fee 30, interest 120, principal 946: which buckets get paid first? The *transaction processing strategy* decides (e.g. *penalties → fees → interest → principal*). See [Loans deep dive](loans-deep-dive.md).
2. **Interest recalculation** — on declining-balance loans, paying early reduces the balance sooner, so future interest should fall; paying late increases it. With *interest recalculation* enabled, Fineract recomputes interest on the actual outstanding balance per day or per period, with a configurable *compounding* rule.
3. **Rescheduling / re-ageing / re-amortization** — formally changing the plan (new dates, spread the overdue amount over remaining installments).

## Fees, penalties and charges
- **Fees**: contractual (disbursement fee, monthly service fee). Can be flat or % of amount/installment.
- **Penalties**: punitive, usually triggered when overdue (late payment penalty).
- Charges have a *time*: at disbursement, specified due date, installment fee, overdue installment.
- **Taxes** can apply on top of charges.

## Arrears, delinquency and aging
- **Overdue / in arrears**: an installment's due date has passed and it's not fully paid.
- **Days past due (DPD)**: days since the oldest unpaid due date.
- **Aging buckets / delinquency classification**: 1–30, 31–60, 61–90, 90+ DPD. Portfolio quality is measured as **PAR30** (portfolio at risk > 30 days) — the headline metric of every microfinance institution.
- **Write-off**: the lender accepts the loss; principal leaves the loan portfolio and becomes an expense.
- **Charge-off**: an accounting decision to treat the loan as non-performing (recognised loss), while collection may continue.

## Savings in one page
- Interest on deposits: choose **balance method** (daily balance vs average daily balance), **compounding period** (daily/monthly…) and **posting period** (when interest is actually credited: monthly/quarterly/annually). Compounding ≠ posting: interest can compound daily but be posted monthly.
- **Fixed deposit**: lump sum, fixed term, pre-closure penalties. **Recurring deposit**: regular instalments.
- **Overdraft**, **minimum balance**, **withholding tax**, **dormancy** (inactive → dormant → escheat).

## Double-entry bookkeeping
Every financial event moves value between **accounts** and is recorded as **debits = credits**. Five account types:

| Type | Increases with | Examples in a lender |
|---|---|---|
| Asset | Debit | Cash, **Loan portfolio** (money clients owe you), Interest receivable |
| Liability | Credit | **Savings deposits** (money you owe clients) |
| Equity | Credit | Share capital, retained earnings |
| Income | Credit | Interest income, fee income |
| Expense | Debit | Loan loss / write-off expense, interest paid on savings |

Worked examples (cash-based accounting):

| Event | Debit | Credit |
|---|---|---|
| Disburse 12,000 | Loan portfolio 12,000 | Cash 12,000 |
| Repayment 1,066.19 (946.19 principal + 120 interest) | Cash 1,066.19 | Loan portfolio 946.19; Interest income 120.00 |
| Write off 5,000 principal | Write-off expense 5,000 | Loan portfolio 5,000 |
| Client deposits 500 to savings | Cash 500 | Savings (liability) 500 |

### Cash vs accrual accounting
- **Cash**: recognise income when money arrives.
- **Accrual**: recognise income when *earned* (interest accrues daily/periodically even if unpaid), recording a **receivable**. Fineract supports *cash*, *accrual (periodic)* and *accrual (upfront)* per product; accrual entries are posted by jobs / Close of Business steps.

Reconciliation, trial balance and period closing all depend on these entries being exactly right. That's why every Fineract change to loan transactions must keep journal entries consistent — and why integration tests often assert journal entries.

## Check yourself
- [ ] Compute the EMI for 50,000 at 18% p.a. monthly over 24 months, then the first two schedule rows.
- [ ] Explain to a client why a 12% flat loan costs more than a 15% declining loan of the same term.
- [ ] A 300 payment arrives against an overdue installment owing penalty 25, fee 50, interest 100, principal 400, with order *penalty → fee → interest → principal*. What's left unpaid in each bucket?
- [ ] Write the journal entries for: accrue 120 interest at month end (accrual accounting), then receive it.
- [ ] Why is "compounding daily, posting monthly" different from "compounding monthly"?
