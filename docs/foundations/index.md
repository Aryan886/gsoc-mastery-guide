# Foundations

These chapters are shared by both tracks. They are the computer-science and engineering ideas that both Fineract and Nest assume you already have. Most review comments a newcomer gets are about these ideas, not about syntax.

| Chapter | Why Fineract needs it | Why Nest needs it |
|---|---|---|
| [HTTP, REST & GraphQL](http-rest-graphql.md) | Everything is a REST call; the web-app is a pure client | GraphQL API, REST v0, Slack webhooks |
| [Databases & transactions](databases.md) | Money must never be half-written; Liquibase migrations on huge tables | PostgreSQL + pgvector; N+1 queries; Django migrations |
| [Concurrency & idempotency](concurrency.md) | Duplicate repayments, loan locks, retries, COB partitioning | Background jobs (RQ), sync jobs, rate-limited GitHub API |
| [Testing theory](testing.md) | Unit, Feign integration, Cucumber E2E | pytest, Jest, Playwright, fuzzing |
| [Git & OSS workflow](git-oss.md) | Squash, Jira keys, rebase on `develop` | Signed + signed-off commits, assigned issues |
