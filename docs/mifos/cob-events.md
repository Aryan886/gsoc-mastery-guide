# 8 · Business date, Close of Business & events

## Business date — "today" is a configuration
A bank's "day" is not the calendar day. A business day may close at 23:45; jobs that close the day must still post to *that* day while new transactions go to the *next*. And after an outage you must be able to process missed days one by one.

Fineract therefore separates:

| Date | Meaning |
|---|---|
| System date | the server clock |
| Tenant date | system date in the tenant's time zone |
| **Business date** | logical date of the current business day (no time part), set via API or job |
| **COB date** | the business date being closed (usually business date − 1) |

When enabled, all business actions (transaction dates, submitted-on dates, validations like "not in the future") use the business date. It lives in `ThreadLocalContextUtil`'s business-date context, set per request/job.

!!! tip "Business date is your best testing tool"
    Integration tests run whole loan lifecycles by moving the business date (`runAt(date, ...)` on the Feign test bases / `FeignBusinessDateHelper`). Never use `LocalDate.now()` in business logic — use the business date service.

## Jobs: Spring Batch + Quartz
- **Quartz** schedules jobs (cron, per tenant); they can also be triggered via API (`/jobs`).
- **Spring Batch** executes them, with its own state tables, chunk-oriented processing (read → process → write in chunks, one transaction per chunk) and JDBC batching.
- Two kinds: **normal** jobs and **partitionable** jobs (remote partitioning: a manager splits work, workers process partitions received over JMS or Kafka; partitions carry the tenant).
- Every scheduled job needs a row in the `job` table (Liquibase seed) and a `JobName` value; `SchedulerJobsTest` checks they match.

## Close of Business (COB)
COB runs a configurable list of **business steps** for each account, for the COB date. For loans (`fineract-loan/.../cob/loan/`):

| Step class | What it does |
|---|---|
| `ApplyChargeToOverdueLoansBusinessStep` | apply overdue penalties |
| `CheckLoanRepaymentDueBusinessStep` / `CheckLoanRepaymentOverdueBusinessStep` / `CheckDueInstallmentsBusinessStep` | raise due/overdue events |
| `UpdateLoanArrearsAgingBusinessStep` | recompute arrears aging |
| `SetLoanDelinquencyTagsBusinessStep` | assign delinquency range/tags |
| `LoanInterestRecalculationCOBBusinessStep` | recalculate interest for recalculation-enabled loans |
| `AddPeriodicAccrualEntriesBusinessStep`, `AccrualActivityPostingBusinessStep` | post accruals |
| `CapitalizedIncomeAmortizationBusinessStep`, `BuyDownFeeAmortizationBusinessStep`, `DeferredChargeAmortizationBusinessStep` | amortize deferred income |

Infrastructure classes in the same package: `LoanCOBPartitioner`, `LoanCOBManagerConfiguration` / `LoanCOBWorkerConfiguration`, `LoanItemReader` / `LoanItemWriter`, `ApplyLoanLockTasklet`, `StayedLockedLoansTasklet`, `UnlockProcessedLoansTasklet`, and **inline COB** (`LoanInlineCOBConfig`, `InlineCOBLoanItemReader/Writer`) to catch up a single loan on demand. Savings and working-capital loans have their own COB jobs.

Steps are **pluggable**: a custom module can add a business step, and the enabled steps and their order are stored per tenant in `m_batch_business_steps` (entity `BatchBusinessStep`) and managed through `ConfigureBusinessStepApiResource` under `/v1/jobs`. A new step = class implementing the COB step interface + configuration + Liquibase seed.

### Loan locking during COB
Table `m_loan_account_locks`:

- **Soft lock**: COB started but the loan's partition isn't picked yet → a real-time write triggers **inline COB** for that loan first, then proceeds.
- **Hard lock**: a worker is processing the loan → real-time writes get **HTTP 409**.
- Stuck locks (failed processing) can be bypassed with `bypass_enabled` so operators can fix accounts via the API; orphaned locks (processed but not removed) are cleaned by `UnlockProcessedLoansTasklet`.
- `last_closed_business_date` on the loan records how far COB has processed it.

## Reliable event framework
Goal: tell external systems what happened, **without** losing events or announcing things that were rolled back.

1. Business code raises **business events** via `BusinessEventNotifierService` (`notifyPreBusinessEvent` / `notifyPostBusinessEvent`, e.g. `LoanDisbursalBusinessEvent`). In-process listeners run **in the same transaction** (if they fail, the business operation rolls back).
2. For external delivery, the event is serialised with **Avro** and stored in an **outbox table** in the same transaction (ACID with the business change).
3. An async processor sends stored events to **ActiveMQ** (or Kafka), **ordered** by business date and then raise order, **at-least-once**, retrying while the broker is down.
4. Events can be **bulked** (e.g. sent once at the end of COB) and enabled/disabled per type (`m_external_event_configuration`; new types are seeded **disabled**).
5. Schemas are published as `fineract-avro-schemas` so consumers can generate POJOs.

Consumers must be idempotent (duplicates are allowed by at-least-once).

## Hooks
After a successful command, the pipeline publishes a hook event; configured **hooks** (webhooks, SMS bridges) react to `entity`/`action` pairs. In enclosing batch transactions, hooks fire only after commit.

## Check yourself
- [ ] COB for 2027-03-10 is running. A repayment arrives via API for a loan whose partition hasn't been processed. What happens? And if a worker is processing it right now?
- [ ] Why are events stored in the DB before being sent to ActiveMQ?
- [ ] You add a new COB business step. What else must you add for it to run in production?
- [ ] Why would a test that uses `LocalDate.now()` pass today and fail at month end?
