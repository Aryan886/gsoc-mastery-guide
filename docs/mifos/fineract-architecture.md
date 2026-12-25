# 4 · Fineract architecture

## Design principles (from Fineract's own docs)
1. **Practically RESTful API** — stateless, resource-oriented, JSON. Every capability is in the API; there is no other way in.
2. **Multi-tenant** — each institution's data lives in its own database/schema.
3. **Extensible** — data tables, custom modules, hooks, custom business steps.
4. **Command–Query Separation** — writes (commands) and reads (queries) take different paths.
5. **Maker-checker** — any write can require approval.
6. **Fine-grained permissions** per API action.
7. **Vertical-slice packaging** — code is grouped by feature, not by layer.

## The module map
Fineract is a Gradle multi-module build (~40 modules). Know what each group owns:

| Group | Modules | Owns |
|---|---|---|
| Kernel | `fineract-core` | shared domain (Money, offices, clients basics, payment types), infrastructure (security, tenants, business date, events, jobs, configuration), command processing |
| Typed command infra | `fineract-command`, `-command-jdbc`, `-command-audit`, `-command-async`, `-command-disruptor`, `-command-idempotency`, `-command-test` | the new CQRS write pipeline (FSIP-5) |
| Cross-cutting | `fineract-security`, `fineract-validation`, `fineract-cob`, `fineract-db`, `fineract-querydsl`, `fineract-document`, `fineract-report` | auth filters, validation, Close of Business framework, DB setup, documents/images, reporting |
| Products | `fineract-loan`, `fineract-progressive-loan`, `fineract-working-capital-loan`, `fineract-loan-origination`, `fineract-savings`, `fineract-shares`, `fineract-charge`, `fineract-tax`, `fineract-rates`, `fineract-fund`, `fineract-investor`, `fineract-account-transfer`, `fineract-branch` | the business features |
| Ledger | `fineract-accounting` | GL accounts, journal entries, accounting processors |
| Assembly | `fineract-provider` | wires everything into the runnable app; still holds many resources/services not yet extracted; Liquibase master changelog |
| Packaging | `fineract-war`, `custom/` | WAR build and the custom-module mechanism |
| Contracts | `fineract-client`, `fineract-client-feign`, `fineract-avro-schemas` | generated API clients, event schemas |
| Tests | `integration-tests`, `twofactor-tests`, `oauth2-tests`, `fineract-e2e-tests-core`, `fineract-e2e-tests-runner` | suites against a running server |
| Docs | `fineract-doc` | AsciiDoc documentation (read `chapters/architecture` and `chapters/command`) |

!!! info "Modularisation is in progress"
    Fineract is still extracting code out of `fineract-provider` into feature modules. Classes for one feature can therefore live in two modules (e.g. `DisburseLoanCommandHandler` in `fineract-loan`, `LoansApiResource` and `LoanWritePlatformServiceJpaRepositoryImpl` in `fineract-provider`). `cross-feature-boundary-violations.adoc` documents the dependencies they're untangling. Don't add new cross-feature imports casually.

## Inside a vertical slice
```text
org/apache/fineract/portfolio/paymenttype/
├── api/            PaymentTypeApiResource        ← JAX-RS endpoints
├── command/        PaymentTypeCreateCommand      ← typed command (new style)
├── handler/        PaymentTypeCreateCommandHandler
├── data/           *Request / *Response / *Data  ← DTOs
├── domain/         PaymentType, PaymentTypeRepository  ← JPA entity + repository
├── mapper/         MapStruct mappers
├── service/        *ReadService(Impl) / *WriteService(Impl)
├── exception/      PaymentTypeNotFoundException
└── starter/        PaymentTypeConfiguration      ← bean wiring
```
Legacy slices also have `serialization/` (`*DataValidator`, JSON helpers using `FromJsonHelper`).

## CQRS in practice
```mermaid
flowchart LR
    subgraph Write path
        A[POST/PUT/DELETE] --> B[Resource] --> C[Command pipeline<br/>auth · audit · maker-checker · idempotency · retry]
        C --> D[Handler] --> E[Write service] --> F[JPA entities] --> DB[(DB)]
    end
    subgraph Read path
        G[GET] --> H[Resource<br/>permission check] --> I[Read service<br/>JDBC SQL / QueryDSL] --> DB
    end
```
- Writes pass through one funnel so every state change is **audited** in `m_portfolio_command_source`, can be **held for approval**, and can be **deduplicated**.
- Reads stay in the "data paradigm": SQL straight into `*Data` DTOs.
- Write services use the object model (entities enforce invariants).

## Multi-tenancy
- A **tenant store** database (`fineract_tenants`) lists tenants and their connection details (`tenant_server_connections`; passwords encrypted with `fineract.tenant.master-password`).
- Each request names its tenant via the `Fineract-Platform-TenantId` header (or `tenantIdentifier` query param), read in `TenantAwareBasicAuthenticationFilter`.
- The tenant is stored in `ThreadLocalContextUtil` (which also holds the auth token, the **business dates** and an action context), and `RoutingDataSource` routes JDBC connections to that tenant's database.
- Liquibase migrates the tenant store and then **every tenant** database at startup (on write instances).
- Consequence for your code: anything running off the request thread (jobs, async handlers, tests) must set the tenant context explicitly and reset it afterwards.

## Instance modes
The same binary can run as different instance types (`application.properties`):

```properties
fineract.mode.read-enabled=${FINERACT_MODE_READ_ENABLED:true}
fineract.mode.write-enabled=${FINERACT_MODE_WRITE_ENABLED:true}
fineract.mode.batch-worker-enabled=${FINERACT_MODE_BATCH_WORKER_ENABLED:true}
fineract.mode.batch-manager-enabled=${FINERACT_MODE_BATCH_MANAGER_ENABLED:true}
```
- **Write** instances serve state-changing APIs, raise events and run migrations.
- **Read** instances serve queries, scalable horizontally against read replicas.
- **Batch** manager/worker instances run jobs and partitioned COB.
Default: all on (single instance). This is why read services must not write, and why some beans are conditional on the mode.

## Security model
- Authentication: HTTP Basic (default), OAuth2 resource server, optional two-factor.
- Authorisation: permission per action checked in resources/command pipeline via `PlatformSecurityContext`; **data scoping** by office hierarchy.
- `SECURITY.md` in the repo defines the threat model and known non-findings — read it before reporting a "vulnerability".
- Production deployments put an **API gateway** in front (TLS, rate limiting, token issuance); Fineract ships a self-signed cert for localhost only.

## Integration surfaces
1. **REST API** (the contract; OpenAPI; backward compatibility checked in CI — see `api-backward-compatibility.adoc`).
2. **Reliable business events** (Avro → ActiveMQ/Kafka) — see [COB & events](cob-events.md).
3. **Hooks/webhooks** fired after commands.
4. **Batch API** (`/batches`) to run several requests in one call, optionally in **one enclosing transaction**.
5. **Extension points**: custom modules (`custom/`), plugin JARs, custom COB business steps, custom command handlers.

Fineract's system overview is explicit that origination workflows, scoring, channel logic and reporting pipelines belong in **surrounding systems**, not in the core. Use that as a test for proposals: "should this live in Fineract at all?"

## Check yourself
- [ ] Draw the request path for `GET /loans/1` and for `POST /loans/1?command=approve`. Where do they diverge?
- [ ] A scheduled job throws "tenant not set". What's missing?
- [ ] Why does Liquibase run only on write instances?
- [ ] Name three things the command pipeline gives a write that a direct service call doesn't.
