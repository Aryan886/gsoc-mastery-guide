# Mifos / Fineract track

## The ecosystem in one picture

```mermaid
flowchart TB
    subgraph Clients["Clients (Mifos Initiative, openMF/*)"]
        W[web-app<br/>Angular]
        R[mifos-x-web-app-react<br/>React]
        M[mifos-mobile / field-officer app<br/>Kotlin Multiplatform]
        MCP[MCP / AI assistant ideas]
    end
    subgraph Core["apache/fineract (Java, Spring Boot)"]
        API[REST API<br/>JAX-RS resources]
        CMD[Command pipeline<br/>audit · maker-checker · idempotency]
        DOM[Domain: clients, loans, savings,<br/>shares, accounting, charges]
        BATCH[Jobs & Close of Business<br/>Spring Batch + Quartz]
        EV[Reliable events<br/>Avro → ActiveMQ/Kafka]
    end
    DB[(Tenant databases<br/>PostgreSQL)]
    W & R & M & MCP -->|HTTPS + JSON| API
    API --> CMD --> DOM --> DB
    BATCH --> DOM
    DOM --> EV
```

**Mifos X** is the product; **Apache Fineract** is the headless engine inside it. Fineract's own system overview says it plainly: it holds the clients, accounts, products, transactions and ledger, and exposes every capability through a single HTTPS REST API — *there is no back door*. Every Mifos front end is "just" a client.

## Why study the backend even if you contribute to the web-app
- Most "UI bugs" in a banking app are really **rule bugs** (wrong schedule, wrong allocation, missing field in the API template).
- Fineract's API has rules the UI must respect: `locale` + `dateFormat` on every write, `template` endpoints, command names, maker-checker responses.
- Mifos GSoC projects increasingly cross the boundary (testing infrastructure, MCP assistants that call the API, mobile apps generated from the OpenAPI spec). Engineers who can read both sides are the ones mentors trust with big projects.

## Reading order

| # | Chapter | You'll be able to… |
|---|---|---|
| 1 | [Money & finance from zero](finance-101.md) | compute an EMI schedule by hand, explain flat vs declining interest, post double-entry journal entries |
| 2 | [Microfinance domain model](microfinance-domain.md) | explain clients/groups/centers, product vs account, maker-checker, office hierarchy |
| 3 | [Java & Spring foundations](java-spring.md) | read any Fineract class: DI, transactions, JPA, JAX-RS, Lombok, Gradle |
| 4 | [Fineract architecture](fineract-architecture.md) | navigate the 40 modules, explain CQRS, multi-tenancy, instance modes, security |
| 5 | [The command pipeline](command-pipeline.md) | trace a write request end to end in both the legacy and the new typed style |
| 6 | [Loans deep dive](loans-deep-dive.md) | explain statuses, schedule generators, transaction processors, payment allocation |
| 7 | [Accounting engine](accounting.md) | predict the journal entries a loan event produces |
| 8 | [Business date, COB & events](cob-events.md) | explain why "today" is configurable and what runs at end of day |
| 9 | [Persistence & Liquibase](persistence.md) | write a migration that passes Fineract's DDL/DML safety checks |
| 10 | [Testing Fineract](testing.md) | pick the right suite and write a Feign integration test |
| 11 | [The web-app on top](web-app.md) | map any screen to its API calls and resolvers |
| 12 | [Contributing like a maintainer](contributing.md) | find real issues, follow both repos' rules, shape a GSoC proposal |

!!! note "Versions this guide was checked against (Dec 2026)"
    Fineract `develop`: Java 25 toolchain, Spring Boot 4.1, Jersey (JAX-RS), EclipseLink JPA, Liquibase, Spring Batch, PostgreSQL primary (MySQL/MariaDB deprecated). web-app `dev`: Angular 20, RxJS 7, Angular Material, ngx-translate, Jest, Playwright.
