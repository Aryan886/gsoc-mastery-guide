# OWASP Nest track

## Why Nest is the target
OWASP GSoC is decentralised: each OWASP project offers ideas and mentors, and OWASP shares its slots among them. So the question isn't "which OWASP repo is most famous" but "which repo is **famous enough to matter**, **consistently gets slots**, and **has engineering depth** you can show".

| Repo | Stars (Dec 2026) | GSoC 2026 projects | Merged PRs, last 90 days | Stack |
|---|---|---|---|---|
| juice-shop/juice-shop | ~14.9k | 0 | 23 | TypeScript/Angular/Node |
| OWASP/Nettacker | ~5.8k | 1 | 39 | Python |
| **OWASP/Nest** | ~0.5k | **4** (and projects in 2025) | **~225** | Python/Django, GraphQL, Next.js, AI/RAG, AWS |
| GenAI-Security-Project/finbot-ctf | ~0.15k | 5 | 19 | Python, agentic AI |
| zaproxy/zaproxy | ~16.6k | n/a — no longer an OWASP project | — | Java |

Nest wins on the combination: it's **OWASP's own platform** (nest.owasp.org — the home of OWASP projects, chapters, contributors, the Slack bot, and the OWASP mentorship portal), maintainers merge actively, and its 2026 GSoC projects covered GraphQL performance and CI/CD, contributor recognition, community snapshots, and board-election verification. It also exposes you to every layer: Django, GraphQL, React/Next.js, search, background jobs, AI/RAG, security scanning and AWS infrastructure.

!!! note "Keep FinBot in view"
    FinBot CTF (OWASP GenAI Security Project) had the most 2026 slots (5) and fits AI/agent-security interests. OWASP allows more than one proposal. This track's [AppSec](appsec-foundations.md) and [AI/RAG](ai-rag.md) chapters transfer directly to it.

## What Nest is
```mermaid
flowchart LR
    subgraph Sources
        OWASPORG[owasp.org project/chapter data]
        GH[GitHub API<br/>OWASP org repos, issues, PRs, users]
        SL[Slack workspace]
    end
    subgraph Backend["backend/ (Django 6, Python 3.13)"]
        CMD[management commands<br/>sync · enrich · aggregate · index]
        DB[(PostgreSQL + pgvector)]
        GQL[GraphQL /graphql/<br/>Strawberry]
        REST[REST /api/v0/<br/>django-ninja + API keys]
        BOT[NestBot<br/>slack-bolt]
        AI[AI app<br/>chunks · embeddings · LangGraph RAG]
        RQ[django-rq workers<br/>Redis]
    end
    ALG[(Algolia search indexes)]
    FE[frontend/ Next.js 16, React 19<br/>Apollo Client, HeroUI, Tailwind]
    Sources --> CMD --> DB
    CMD --> ALG
    DB --> GQL --> FE
    DB --> REST
    ALG --> FE
    AI --> DB
    BOT --> AI
    SL <--> BOT
```

## Reading order
| # | Chapter | You'll be able to… |
|---|---|---|
| 1 | [AppSec from first principles](appsec-foundations.md) | reason about the OWASP Top 10:2025, threat-model a feature, review a PR for security |
| 2 | [Python & Django foundations](python-django.md) | read any Nest backend module: models, managers, migrations, commands, settings |
| 3 | [Nest architecture](nest-architecture.md) | navigate apps, request paths, auth, caching, search |
| 4 | [GraphQL with Strawberry](graphql.md) | add a field/query without N+1, with permissions |
| 5 | [The data pipeline](data-pipeline.md) | explain how GitHub/owasp.org data becomes Nest pages and health scores |
| 6 | [AI, RAG & NestBot](ai-rag.md) | explain chunking, embeddings, pgvector search and the LangGraph agent |
| 7 | [Frontend (Next.js)](frontend.md) | trace a page to its GraphQL operation and generated types |
| 8 | [DevSecOps & infrastructure](devsecops.md) | explain every security gate in Nest's CI and the AWS/OpenTofu layout |
| 9 | [Contributing & GSoC](contributing.md) | follow Nest's strict contribution workflow and write a credible proposal |

!!! note "Versions checked (Dec 2026)"
    Backend: Python ^3.13, Django 6.1, strawberry-graphql + strawberry-graphql-django, django-ninja, django-rq, django-redis, algoliasearch-django, pgvector, openai, langchain-core, langgraph, slack-bolt, PyGithub, Sentry. Frontend: Next.js 16, React 19, Apollo Client 4, HeroUI, Tailwind 4, TypeScript, Jest, GraphQL Codegen, NextAuth. Infra: OpenTofu on AWS.
