# Mastery checklists

Tick these off honestly, **without AI help**. Each item is something a maintainer would expect a strong GSoC contributor to do unaided. When a whole section is ticked, you're ready to drive AI in that area: you'll know when it's wrong.

## Foundations
- [ ] Explain safe vs idempotent HTTP methods and why `POST` needs idempotency keys.
- [ ] Explain CSRF and CORS, and why they solve different problems.
- [ ] Draw the lost-update anomaly and fix it with optimistic locking.
- [ ] Explain N+1 and fix it in JPA and in Django.
- [ ] Explain the outbox pattern and at-least-once delivery.
- [ ] Write a regression test that fails without your fix, and prove it does.
- [ ] Rebase a feature branch, resolve a conflict, and force-push safely.

## Mifos / Fineract
**Domain**
- [ ] Compute an EMI schedule (3 rows) by hand; explain flat vs declining.
- [ ] Allocate a partial overdue payment under two different strategies.
- [ ] Write journal entries for disbursement, accrual, repayment and write-off (cash and accrual).
- [ ] Explain JLG vs GLIM, maker-checker, and office-hierarchy scoping.

**Architecture**
- [ ] Name the module that owns loans, progressive loans, accounting, COB and typed commands.
- [ ] Trace `POST /loans/{id}?command=disburse` through every class to the journal entries.
- [ ] Explain how a request finds its tenant database.
- [ ] Explain read/write/batch instance modes.

**Change skills**
- [ ] Implement a small write endpoint in the **typed** command style.
- [ ] Write Liquibase changesets that pass the registration, DDL and DML safety checks.
- [ ] Add the seed rows a new command needs (`m_permission` + `_CHECKER`).
- [ ] Write a Feign integration test using `runAt` and `FeignCalls`.
- [ ] Explain soft vs hard loan locks during COB.
- [ ] Map one web-app screen to its resolver, service method and Fineract endpoint.

**Contribution**
- [ ] Have merged PRs in both `apache/fineract` and `openMF/web-app`, following each repo's title, signing and AI-disclosure rules.
- [ ] Reviewed at least three other people's PRs with substantive comments.

## OWASP Nest
**Security**
- [ ] List the OWASP Top 10:2025 and give a Nest-specific example for each.
- [ ] Threat-model a proposed Nest feature with STRIDE.
- [ ] Explain prompt injection risks in NestBot and two mitigations.
- [ ] Explain what each security gate in Nest's CI catches.

**Backend**
- [ ] Explain Nest's apps and which one owns a given feature.
- [ ] Add a model field, migration, GraphQL field (with permissions and prefetch) and test.
- [ ] Measure and reduce the query count of a GraphQL query.
- [ ] Explain the update → enrich → index pipeline and make a sync command idempotent and resumable.
- [ ] Explain chunking, embeddings, cosine similarity and the LangGraph retrieve/generate/evaluate loop.

**Frontend & infra**
- [ ] Trace a page to its GraphQL operation and generated types; regenerate types after a schema change.
- [ ] Explain server vs client components in the App Router.
- [ ] Draw Nest's AWS layout and name the security control at each hop.

**Contribution**
- [ ] Signed and signed-off commits configured; `make check-test` passes locally in WSL.
- [ ] Several merged PRs in one focused area, plus reviews.
- [ ] Proposal drafted with a security section and an "LLM Usage Considerations" section, discussed with mentors.
