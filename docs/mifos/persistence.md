# 9 · Persistence & Liquibase

Read [Databases & transactions](../foundations/databases.md) first. This chapter is the Fineract-specific rulebook, condensed from `.agents/skills/fineract-database/SKILL.md` and `fineract-doc/.../architecture/persistence.adoc`. Those files win if they disagree with this page.

## Databases
- **PostgreSQL** is the supported database. MySQL/MariaDB are **deprecated** (FSIP-9) but still tested in CI on every PR.
- Database type is resolved from the JDBC driver (`DatabaseTypeResolver`); DB-specific SQL goes through `DatabaseSpecificSQLGenerator` — extend it rather than hard-coding a function.

## Data-access rules
- JPA via **EclipseLink** for writes; native SQL/JDBC for performance-sensitive reads.
- **Every new relationship `FetchType.LAZY`** — PRs adding `EAGER` are rejected.
- No Lombok `@Data` on entities.

## Where a changelog goes
Liquibase runs only what `fineract-provider/src/main/resources/db/changelog/db.changelog-master.xml` reaches.

| Tables of | Parts directory | Included by |
|---|---|---|
| Tenant DB (core) | `fineract-provider/src/main/resources/db/changelog/tenant/parts` | `tenant/changelog-tenant.xml` |
| Tenant store (`fineract_tenants`) | `.../db/changelog/tenant-store/parts` | `tenant-store/changelog-tenant-store.xml` |
| Modules with their own tree (loan, savings, progressive loan, working capital loan, loan origination, investor, command) | `<module>/src/main/resources/db/changelog/tenant/module/<name>/.../parts` | that module's `module-changelog-master.xml` |

1. Put the change in the tree of the module that **owns the table**. Core parts that alter module tables go in `tenant/final-changelog-tenant.xml` (runs after modules).
2. Name: next free number + description, e.g. `0248_add_dates_to_client_identifier.xml`; add the `<include>` at the end of the master. Renumber if another PR takes your number first.
3. Run `./scripts/check-liquibase-changelog-registration.sh --base-ref origin/develop` (CI runs it too). **Run it again after resolving merge conflicts** in a master changelog — a lost include silently never runs.
4. **Never edit, rename or move** a changeset already on `develop` (Liquibase identifies changesets by id + author + **file path**, and checksums them).

## Contexts
`mysql`, `postgresql`, `tenant_db`, `tenant_store_db`, active Spring profiles. Never `initial_switch`. Master includes already set `tenant_db`/`tenant_store_db`; add `context="postgresql"` / `context="mysql"` only where SQL or types differ — then write **one changeset per database**. Use `${current_date}`, `${current_datetime}`, `${uuid}` properties.

## DDL safety (CI: `verify-liquibase-ddl-safety.yml`)
Run locally: `./scripts/check-liquibase-ddl-safety.sh --base-ref origin/develop --head-ref HEAD`

- MySQL date-times must be `DATETIME(6)`; PostgreSQL `_utc`/audit columns are `TIMESTAMP WITH TIME ZONE`.
- Index on an existing table: PostgreSQL `CREATE INDEX CONCURRENTLY` in a changeset with `runInTransaction="false"` + `context="postgresql"`, plus a separate MySQL changeset (example: `0177_acc_journal_entry_index.xml`).
- `dropColumn`, `dropTable`, rename, `modifyDataType`, `addNotNullConstraint`, `addColumn nullable=false` without default **block** on tables in `config/liquibase/critical-tables.txt`.
- On **high-volume** tables: FK/unique/not-null additions, type changes, `addColumn` with computed defaults block. On PostgreSQL add FKs `NOT VALID` then `VALIDATE CONSTRAINT` later; backfill in batches.

## DML safety (CI: `verify-liquibase-dml-safety.yml`)
`scripts/liquibase-dml-safety/check.py` parses `INSERT/UPDATE/DELETE/SELECT` against high-volume tables (`config/liquibase/high-volume-tables.txt` + all their FK children):

- Layer 1: no `WHERE`, or a non-indexable filter, correlated subqueries, join backfills, full `GROUP BY/DISTINCT/ORDER BY` → block (rules `DML-01`…`DML-12`).
- Layer 2: `EXPLAIN` on PostgreSQL with production-like statistics (`volume-profile.txt`); sequential scans block.
- Batched backfill pattern (one changeset per DB, `runInTransaction="false"`, keyset pagination on `id`, `LIMIT ~10000`, `COMMIT` per batch) → warning only.

## Backward compatibility (rolling upgrades)
Old code runs against the new schema during upgrades. Add columns nullable or with default; drop/rename only after a release where nothing uses them. CI proves it: `verify-liquibase-backward-compatibility.yml` (old backend then new backend on the same DB), `regression-safety-db-changes.yml` (old code/old schema, old code/new schema, new code/new schema), `liquibase-only-postgresql.yml`.

## Seed rows your code expects
| You add | Insert into | Watch out |
|---|---|---|
| A command / permissioned action | `m_permission` + `<CODE>_CHECKER` row | superuser tests won't notice it's missing; maker-checker will |
| A global configuration | `c_configuration` | update `GlobalConfigurationHelper` in integration tests |
| A scheduler job | `job` | `SchedulerJobsTest` compares counts |
| An external event type | `m_external_event_configuration` (enabled = false) | update `ExternalEventConfigurationTestData` |

Guard inserts with `<preConditions onFail="MARK_RAN">` + `sqlCheck`.

## Verify
1. Registration + DDL scripts.
2. Start the backend on a **fresh** DB and read which changesets ran; then on a DB created by `develop` (upgrade path).
3. If you wrote one-DB-only changesets, check the other DB or watch the MySQL/MariaDB CI jobs.

## Check yourself
- [ ] Write the changesets to add a nullable `external_ref` column + index to `m_loan_transaction` that pass both safety checks.
- [ ] Why can't you fix a typo in a changeset that's already on `develop`?
- [ ] Your new command works in tests but returns `PermissionNotFoundException` for a bank with maker-checker. Why?
