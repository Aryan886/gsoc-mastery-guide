# 2 · Microfinance domain model

## Why microfinance is different from "a bank"
Microfinance institutions (MFIs) lend small amounts to people without collateral or credit history. Two innovations make that work, and both shape Fineract's data model:

1. **Group lending / joint liability** (the Grameen model): borrowers form groups; peers guarantee each other, so social pressure replaces collateral.
2. **Field operations**: loan officers travel to villages and meet groups at fixed times — **meetings**, **collection sheets** and **centers** exist because repayments are collected in person, in bulk.

## The core entities

```mermaid
erDiagram
    OFFICE ||--o{ OFFICE : "parent of"
    OFFICE ||--o{ STAFF : employs
    OFFICE ||--o{ CLIENT : serves
    CENTER ||--o{ GROUP : contains
    GROUP }o--o{ CLIENT : "has members"
    STAFF ||--o{ CLIENT : "loan officer of"
    PRODUCT ||--o{ ACCOUNT : "template for"
    CLIENT ||--o{ ACCOUNT : owns
    GROUP ||--o{ ACCOUNT : owns
    ACCOUNT ||--o{ TRANSACTION : has
    TRANSACTION ||--o{ JOURNAL_ENTRY : "posts"
```

### Offices (branches) and the hierarchy
Offices form a tree: head office → regions → branches. Fineract stores the position as a dot-delimited **hierarchy path** (`.`, `.1.`, `.1.2.`). **Data scoping** uses it as a prefix: a user sees their own office and its descendants, never a parent or sibling. Recent changes extended these checks to many loan/savings write operations and account transfers (see `office-hierarchy-access.adoc` in `fineract-doc`). Any new endpoint that loads accounts must respect this scope — a classic security review point.

### Staff and loan officers
Staff belong to an office; a *loan officer* is a staff member assigned to clients/groups/loans. Reassigning loan officers (single and bulk) is its own command.

### Clients
A client (person or legal entity) has a lifecycle — `ClientStatus`: `PENDING(100)`, `ACTIVE(300)`, `TRANSFER_IN_PROGRESS(303)`, `TRANSFER_ON_HOLD(304)`, `CLOSED(600)`, `REJECTED(700)`, `WITHDRAWN(800)`. KYC data: identifiers (national ID, passport), addresses, family members, documents and images.

### Groups and centers
- **Group**: a set of clients (usually 5–30) who meet together and may guarantee each other.
- **Center**: a set of groups meeting at the same place/time; the unit of a field officer's route.
- Both have their own lifecycle (pending, active, closed) and can hold accounts.

### Products vs accounts
A **product** is a template defined by the institution (*"Women's Business Loan: 6–24 months, 18–24% declining, monthly, 1% disbursement fee"*). An **account** is one client's (or group's) instance, which copies and may override product values within allowed ranges. Products exist for loans, savings, fixed/recurring deposits and shares.

!!! tip "Product settings change behaviour forever"
    Many product attributes (repayment strategy, interest recalculation, accounting rule) are copied at account creation. Fineract's advanced payment allocation doc says changing product allocation rules affects only **newly created** accounts. Keep this in mind when you reason about bugs on old accounts.

### Loan account types
`AccountType` in Fineract: `INDIVIDUAL`, `GROUP`, `JLG` (joint liability group: an individual loan given in a group context), `GLIM` (group loan, individually monitored: one group loan split into per-member child loans), `GSIM` (the savings equivalent).

## Cross-cutting concepts

### Maker-checker (four-eyes principle)
A maker submits a change; a checker approves it before it takes effect. In Fineract it is configured **per command/permission**. When enabled, the command is validated and *then rolled back* and stored as *pending* in the command audit table (`m_portfolio_command_source`) until a checker approves. This is why every new write command needs a permission row **and** a `<CODE>_CHECKER` row.

### Permissions and roles
Each API action maps to a fine-grained permission (`CREATE_LOAN`, `DISBURSE_LOAN`, `READ_CLIENT`…). Roles bundle permissions; users have roles. New commands without permission rows pass tests that run as superuser and then fail in production with maker-checker on — Fineract's database skill calls this out explicitly.

### Data tables (extensibility)
Institutions need extra fields per country (caste, business type, GPS). Instead of schema forks, Fineract lets admins create **datatables** attached to entities (client, loan, office…) via the API (`DatatablesApiResource`). Your UI and API code must tolerate them.

### Reports
Fineract stores report definitions (SQL "stretchy" reports, Pentaho/BIRT integrations) and runs them via `RunreportsApiResource`. Reports are a security surface: SQL comes from configuration and must be validated.

### Collection sheets and meetings
A **calendar** attaches recurring meetings to centers/groups; a **collection sheet** is the expected repayments/deposits for a meeting, saved in bulk. This is why "bulk" endpoints and batch APIs exist.

### Holidays, working days, business date
Due dates that fall on holidays/non-working days are moved according to rules (next working day, same day…). Combined with the **business date** (a logical "today", see [COB](cob-events.md)), these explain many "why is the due date X?" questions.

### Delinquency, collateral, guarantors, credit bureau
- **Delinquency ranges/buckets** classify loans by days past due, and can be paused.
- **Collateral** and **guarantors** (including guarantees backed by savings holds).
- **Credit bureau** integrations exist as pluggable modules.

## Reading the domain in code
`fineract-core/.../portfolio/` and `fineract-provider/.../portfolio/` contain vertical slices named after these concepts: `client`, `group`, `loanaccount`, `loanproduct`, `savings`, `shareaccounts`, `charge`, `calendar`, `meeting`, `collectionsheet`, `collateralmanagement`, `delinquency`, `loanorigination`, `paymenttype`, `transfer`, `tax`… Each roughly follows `api / data / domain / service / handler / serialization`.

## Check yourself
- [ ] Explain JLG vs GLIM to a non-banker.
- [ ] A branch user in office `.1.2.` calls `GET /loans/77`, which belongs to office `.1.3.`. What should happen and why?
- [ ] You add a new write command `RECALCULATE_FOO`. Which seed rows do you need and what breaks without them?
- [ ] Why can't a field officer's collection-sheet save be implemented as 40 separate REST calls without thinking about transactions?
