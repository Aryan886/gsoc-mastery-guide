# HTTP, REST & GraphQL

## HTTP from first principles

HTTP is a **request/response text protocol** over a TCP (or QUIC) connection. A request is:

```http
POST /fineract-provider/api/v1/loans/42?command=disburse HTTP/1.1
Host: localhost:8443
Fineract-Platform-TenantId: default
Authorization: Basic bWlmb3M6cGFzc3dvcmQ=
Content-Type: application/json
Idempotency-Key: 7f9c1c1e-...

{"actualDisbursementDate":"01 January 2027","dateFormat":"dd MMMM yyyy","locale":"en"}
```

- **Method** says what kind of action. *Safe* methods (`GET`, `HEAD`) must not change state. *Idempotent* methods (`GET`, `PUT`, `DELETE`) give the same result if repeated. `POST` is neither — which is why repeat-safety for `POST` needs an **idempotency key** (see [Concurrency](concurrency.md)).
- **Headers** carry metadata: auth, content type, tenant, caching, idempotency.
- **Status codes**: `2xx` success, `3xx` redirect, `4xx` the client's fault (`400` bad input, `401` not authenticated, `403` not allowed, `404` missing, `409` conflict, `425` too early), `5xx` the server's fault.
- HTTP is **stateless**: each request carries everything needed. Sessions are layered on top with cookies or tokens.

### Authentication vs authorisation
- **Authentication** = *who are you?* (Basic auth, OAuth2 bearer token, session cookie, API key).
- **Authorisation** = *what may you do?* (roles, permissions, object-level checks).
Fineract does both itself (fine-grained permissions per command). Nest uses GitHub OAuth (via NextAuth on the frontend) plus API keys for its REST API.

### Cookies, CORS and CSRF (you need these for Nest)
- **Same-origin policy**: scripts from `a.com` can't read responses from `b.com`.
- **CORS** is the server opting in to cross-origin reads (`Access-Control-Allow-Origin`). Nest uses `django-cors-headers`.
- **CSRF**: a browser automatically sends cookies with requests to a site, so a malicious page can make the user's browser send a state-changing request. Defence: a token the attacker can't read (Django's CSRF token; Nest exposes `/csrf/` and wraps `/graphql/` in `csrf_protect`), plus `SameSite` cookies.

## REST
REST models the system as **resources** (nouns) with URLs, manipulated with HTTP verbs. Fineract calls itself *"practically RESTful"*: resource-oriented and stateless, but actions that aren't CRUD are expressed as a `command` query parameter:

```text
POST /loans/{id}?command=approve
POST /loans/{id}?command=disburse
POST /loans/{id}/transactions?command=repayment
```

This is a pragmatic choice: a loan has dozens of state transitions, and each becomes a command routed through the [command pipeline](../mifos/command-pipeline.md).

Fineract also has **template endpoints** (`GET /loans/template?...`) that return everything a form needs — dropdown options, product defaults. The web-app relies on these heavily.

### OpenAPI
An OpenAPI document is a machine-readable contract of every endpoint, its parameters and its schemas. Fineract generates its descriptor from Swagger annotations on `*ApiResource` classes and `*ApiResourceSwagger` helper classes, then generates **client SDKs** (`fineract-client`, `fineract-client-feign`). Consequence: **if a field is missing in the generated client, the fix is in the Swagger class on the backend**, not a workaround in the caller.

## GraphQL
GraphQL exposes **one endpoint** and a **typed schema**. The client sends a query describing exactly the shape it wants:

```graphql
query {
  project(key: "nest") {
    name
    starsCount
    recentIssues(limit: 5) { title author { login } }
  }
}
```

Core ideas:

- **Schema** of types (`ProjectNode`), fields, and root types `Query` / `Mutation`.
- **Resolvers**: a function per field that produces its value.
- The client chooses the shape → no over-fetching, one round trip.

### The N+1 problem (the #1 GraphQL performance bug)
Resolving `recentIssues` for 50 projects naively runs 1 query for projects + 50 queries for issues (+50×5 for authors…). Fixes:

- **Batching** with a DataLoader: collect all keys requested in one tick, fetch them in one query.
- **ORM prefetching**: `select_related` (SQL join, for FK/one-to-one) and `prefetch_related` (second query with `IN (...)`, for reverse FK/M2M). Strawberry-Django's `DjangoOptimizerExtension` does this automatically from the query shape; fields can also declare `prefetch_related=[...]` — Nest's `ProjectNode` does exactly this.

A 2026 Nest GSoC project was literally *"Optimize Nest GraphQL API and CI/CD"* — fixing N+1 with DataLoaders.

### GraphQL security
- **Query depth/complexity limits** — a nested query can be exponentially expensive. Nest uses Strawberry's `QueryDepthLimiter`.
- **Introspection** lets anyone download your schema; Nest disables it outside development (`DisableIntrospection`).
- Authorisation must be per field/object, not just per endpoint — there's only one endpoint.

## Check yourself
- [ ] Why does `POST /loans/1?command=disburse` need an idempotency key while `PUT` might not?
- [ ] Explain CSRF to someone in three sentences, and why a token defeats it.
- [ ] Given a GraphQL query over 100 projects with their 5 latest PRs and each PR's author, how many SQL queries run naively? With `prefetch_related`?
- [ ] Where would you fix a field that's missing from Fineract's generated Feign client?
