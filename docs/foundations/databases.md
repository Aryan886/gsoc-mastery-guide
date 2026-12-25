# Databases & transactions

Both repos sit on **PostgreSQL**. Fineract also still supports MySQL/MariaDB (deprecated). If you understand this chapter, half of the backend review comments you'll get stop being mysterious.

## The relational model in one page
- Data lives in **tables** of rows; each row has a **primary key**.
- Relationships are expressed by **foreign keys** (a `m_loan.client_id` pointing at `m_client.id`).
- **Normalisation**: store each fact once; join to combine. Fineract's schema is heavily normalised (`m_loan`, `m_loan_repayment_schedule`, `m_loan_transaction`, `acc_gl_journal_entry`, …).
- **SQL** is declarative: you say *what* you want, the **query planner** decides *how* (which index, which join algorithm). `EXPLAIN` shows you the plan.

## Indexes
An index (usually a B-tree) is a sorted copy of some columns pointing at rows. It turns "scan 10 million rows" into "walk ~23 tree levels".

- Speeds up `WHERE`, `JOIN`, `ORDER BY` on the indexed columns (leftmost-prefix rule for composite indexes).
- Costs writes and disk; every insert updates every index.
- Creating an index on a big table **locks it** unless you use `CREATE INDEX CONCURRENTLY` (PostgreSQL). Fineract's CI *blocks* a `<createIndex>` on an existing table for exactly this reason — see [Persistence & Liquibase](../mifos/persistence.md).

## Transactions and ACID
A **transaction** groups statements into one unit:

- **Atomicity** — all or nothing. A loan repayment that inserts a transaction row, updates 3 installments and posts 2 journal entries must never be half-applied.
- **Consistency** — constraints (FKs, uniques, checks) hold before and after.
- **Isolation** — concurrent transactions don't see each other's half-done work (to a configurable degree).
- **Durability** — once committed, it survives a crash (write-ahead log).

### Isolation levels and anomalies
| Level | Prevents | Still allows |
|---|---|---|
| Read committed (PostgreSQL default) | dirty reads | non-repeatable reads, phantoms, lost updates |
| Repeatable read | + non-repeatable reads | (in PG) serialization failures you must retry |
| Serializable | everything | more aborts → retries |

The **lost update** is the classic money bug: two requests read balance 100, both subtract 30, both write 70. Defences:

- **Pessimistic locking**: `SELECT ... FOR UPDATE` — the second waits.
- **Optimistic locking**: a `version` column; the update says `WHERE id=? AND version=?`, and 0 rows updated means someone beat you → retry or fail. JPA's `@Version` does this. Fineract's command processor explicitly handles optimistic-lock failures.
- **Application-level locks**: Fineract's `m_loan_account_locks` table locks loans during Close of Business.

## ORMs: JPA and Django ORM
An ORM maps rows to objects. You get productivity; you pay with hidden queries.

- **Lazy vs eager loading** — lazy loads a relation only when touched (risk: N+1); eager always loads it (risk: loading the world). Fineract's rule: new relationships **must** be `FetchType.LAZY`.
- **Unit of work / dirty checking** — JPA tracks loaded entities and flushes changes at commit; you often never call `save`.
- **N+1** — loop over 100 loans touching `loan.getClient()` → 101 queries. Fix with fetch joins (JPA) or `select_related`/`prefetch_related` (Django).
- **When to drop to SQL** — reporting and list screens. Fineract's *read* side mostly uses plain JDBC (`JdbcTemplate`) with hand-written SQL, and its *write* side uses JPA (that's its [CQRS](../mifos/fineract-architecture.md) split).

## Schema migrations
A migration is a versioned, ordered script that changes the schema. Tools: **Liquibase** (Fineract), **Django migrations** (Nest).

Rules that are true everywhere:

1. **Never edit a migration that has shipped** — add a new one. Tools checksum applied migrations.
2. **Backward compatibility**: during a rolling deploy, *old code runs against the new schema*. So add columns as nullable or with a default; drop/rename only after a release where nothing uses them (expand → migrate → contract).
3. **Big tables**: avoid full-table rewrites/locks; backfill in batches.

## PostgreSQL extras you'll meet
- `TIMESTAMP WITH TIME ZONE` vs without — store instants in UTC.
- `NUMERIC(19,6)` for money — **never** floating point (see [Finance 101](../mifos/finance-101.md)).
- **pgvector** (Nest) adds a `vector` column type and similarity operators for embeddings — see [AI, RAG & NestBot](../owasp/ai-rag.md).

## Check yourself
- [ ] Draw the lost-update anomaly on a timeline and fix it two different ways.
- [ ] Why does adding a `NOT NULL` column without default to `m_loan_transaction` break a rolling deploy?
- [ ] When would you pick `select_related` vs `prefetch_related`?
- [ ] What does `EXPLAIN` showing `Seq Scan` on a 50M-row table tell you?
