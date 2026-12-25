# GSoC Mastery Guide

A first-principles guide to becoming a **real contributor** — someone a maintainer trusts — in two codebases:

| Track | Repository you target | What it is | Why this one |
|---|---|---|---|
| **Mifos** | [`apache/fineract`](https://github.com/apache/fineract) (backend) + [`openMF/web-app`](https://github.com/openMF/web-app) (UI on top) | The open-source core-banking engine behind Mifos X | Every Mifos UI, mobile app and MCP idea is a client of Fineract. If you understand the backend, you understand the whole ecosystem. |
| **OWASP** | [`OWASP/Nest`](https://github.com/OWASP/Nest) | OWASP's own community platform: Django + GraphQL backend, Next.js frontend, AI/RAG, Slack bot, AWS infra | 4 accepted GSoC projects in 2026 (behind FinBot's 5, level with BLT), ~225 PRs merged in 90 days, full-stack engineering depth. |

!!! info "Why Nest and not Juice Shop / ZAP?"
    Juice Shop (~15k ⭐) is OWASP's most-starred flagship, but it had **zero** GSoC 2026 projects. ZAP (~16k ⭐) left OWASP in 2023 and is no longer an OWASP project. Nettacker (~6k ⭐) had one. In 2026 OWASP's 26 slots went to: FinBot CTF 5, Nest 4, BLT 4, Cornucopia 3, OpenCRE 3, OWTF 3, and one each for Nettacker, PyGoat, Honeypot and DSOMM. Nest also had projects in 2025. **Nest is the highest-probability, highest-engineering-depth OWASP target.** (Data checked December 2026 from the GSoC archive and GitHub.)

## How this guide is organised

```mermaid
flowchart LR
    A[Start here<br/>driving AI, reading code] --> B[Foundations<br/>HTTP, DBs, concurrency, testing, git]
    B --> C[Mifos track<br/>finance → domain → Java/Spring → Fineract internals]
    B --> D[OWASP track<br/>AppSec → Django → Nest internals → AI/infra]
    C --> E[Mastery checklists]
    D --> E
```

Every chapter follows the same shape:

1. **First principles** — the idea from zero, with no codebase assumed.
2. **How the repo does it** — real class names, file paths and conventions taken from the source (checked against `develop`/`main` in December 2026).
3. **Check yourself** — questions you should be able to answer *without* AI. If you can't, you are not ready to drive AI on that area yet.

!!! tip "The single rule behind this guide"
    AI can write code. It cannot tell you **whether the change is the right one** — that depends on the *domain* (what should a loan do?) and the *system* (where does this change belong, what does it break?). This guide is about acquiring exactly those two things.

## Using it

- Use the search bar (`/` shortcut) — every class name in the guide is searchable.
- The **Foundations** tab is shared by both tracks. Don't skip it; most "mindless PRs" fail on idempotency, transactions or test design, not on syntax.
- Keep a local clone of each repo open next to the guide. Every "How the repo does it" section names a path; open it and read it.
- Work through [Mastery checklists](checklists.md) at the end of each track.
