# Concurrency, idempotency & distributed basics

## Why this matters
A banking engine's worst bugs are not exceptions — they are **money moving twice** or **state changing under someone's feet**. A community platform's worst bugs are sync jobs that hammer an API, race each other, or leave half-updated data.

## Concurrency vs parallelism
- **Concurrency**: many things *in progress* at once (interleaved).
- **Parallelism**: many things *executing* at the same instant.
A web server handling 200 requests is concurrent; whether they're parallel depends on cores/threads. Every concurrent access to shared state (a DB row, a cache key, a Python dict) is a potential race.

### Race conditions
The outcome depends on timing. Classic: *check-then-act* ("if no repayment with this reference exists, insert one") — two requests both check, both insert. Fixes: a **unique constraint** (let the DB arbitrate), a **lock**, or an **atomic operation**.

### Thread-local context
Servlet-style servers (Fineract on Tomcat/Spring) use one thread per request. Request-scoped data (tenant, user, business date) is stored in **ThreadLocals** — Fineract's `ThreadLocalContextUtil`. Consequences: tests must set and **reset** it; work handed to another thread loses it unless copied explicitly.

## Idempotency
An operation is idempotent if doing it twice has the same effect as once. Networks fail *after* the server acts but *before* the client hears back, so clients retry. Without idempotency a retry is a second payment.

Mechanism (the one Fineract uses):

1. Client sends an `Idempotency-Key` header (unique per logical operation).
2. Server stores the key **before** executing, claiming it with a **unique constraint** so exactly one concurrent request wins.
3. A repeat with the same key gets the **stored result** (Fineract adds `x-served-from-cache: true`), or `425 Too Early` if the original is still running.

## Retries, backoff and transient errors
Retry only **transient** failures (deadlock, lock timeout, optimistic-lock conflict, 503), with **exponential backoff + jitter**, and only if the operation is idempotent. Fineract wraps command execution in Resilience4j retry (`@Retry` on typed handlers; a `RetryConfigurationAssembler` in the legacy pipeline) and classifies which errors are recoverable.

## Delivery guarantees for events
- **At-most-once**: may lose messages.
- **At-least-once**: may duplicate → consumers must be idempotent.
- **Exactly-once**: very expensive; usually *effectively-once* = at-least-once + idempotent consumer.

### The outbox pattern
"Write to the DB **and** publish to Kafka" can't be atomic across two systems. Solution: write the event into an **outbox table in the same DB transaction**, and have an async publisher send it later. This is exactly Fineract's [Reliable event framework](../mifos/cob-events.md): events are saved in the business transaction, then sent to ActiveMQ/Kafka, ordered, at-least-once, as Avro.

## Batch processing and partitioning
Processing millions of rows needs:
- **Chunking**: commit every N items, not per item or all at once.
- **Partitioning**: split the ID range across workers (Fineract's Loan COB uses Spring Batch *remote partitioning* via JMS/Kafka with a manager and workers).
- **Restartability**: a crashed job resumes without redoing committed chunks.

## Background jobs in web apps (Nest)
Long work (calling the GitHub API for thousands of repos, generating embeddings) must not run inside a web request. Nest uses **Redis-backed queues** (`django-rq`) and management commands run on a schedule. Same rules apply: make each job idempotent, handle rate limits (HTTP 403/429 from GitHub), and make partial failure safe to rerun.

## Check yourself
- [ ] A client times out on `POST repayment` and retries. Walk through what Fineract does on the second request in each of the three cases (done, still running, never started).
- [ ] Why is "check if exists, then insert" broken, and what's the database-level fix?
- [ ] Why can't you just publish to the broker inside the transaction? What does the outbox buy you?
- [ ] Your Nest sync command dies halfway through 5,000 repos. What must be true so that rerunning it is safe?
