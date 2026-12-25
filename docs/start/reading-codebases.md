# Reading an unfamiliar codebase

Big codebases (Fineract has ~40 Gradle modules and 10+ years of history) are never "read". They are **navigated** with a question in hand.

## First principles

A server application is a set of **entry points** (HTTP routes, scheduled jobs, message consumers, CLI commands) that eventually **read or change state** (a database). Everything else — services, helpers, mappers — sits on the path between the two. To understand any behaviour:

1. Find the entry point.
2. Follow the path to the state change.
3. Note every **decision point** (validation, permission check, branch on configuration) on the way.

## A repeatable method

### Step 1 — Get the map (30 minutes, once)
- Read `README`, `CONTRIBUTING`, `AGENTS.md`.
- List top-level modules/apps and write one line per module on what it owns.
- Find the **build file** (Gradle/`pyproject.toml`/`package.json`) to know the frameworks and versions — they dictate idioms.
- Find **where config lives** (`application.properties`, Django `settings/`, `.env` samples).

### Step 2 — Pick one user action and trace it
Choose something concrete ("disburse a loan", "list OWASP projects on the homepage"). Then:

```text
UI click → HTTP request (method, URL, body)   ← browser devtools / Network tab
         → route/resource method             ← grep the URL path
         → service / command handler         ← follow the call
         → domain object / model             ← where the rule lives
         → repository / ORM / SQL            ← what hits the DB
         → response serialisation            ← what goes back
```

Write this trace down. It is your personal map and becomes the backbone of any proposal.

### Step 3 — Read tests as specifications
Tests tell you the *intended* behaviour and the *setup* needed to exercise it. In Fineract the integration tests (`integration-tests/`) are the best executable documentation of the API. In Nest, `backend/tests/` mirrors `backend/src/apps/`.

### Step 4 — Use history
- `git log -p --follow <file>` — why does this look weird? Usually a bug fix with context.
- `git blame` a confusing line, then open the PR/Jira ticket.
- Search closed PRs for the class name — maintainers' review comments are the best style guide there is.

### Step 5 — Run it and break it
Set a breakpoint or add a log line on the path you traced. Change an input; watch which branch runs. Ten minutes in a debugger beats an hour of reading.

## Tools that matter

| Need | Tool |
|---|---|
| Find symbol definitions/usages | IntelliJ (Java), VS Code/Pylance (Python), `rg` (ripgrep) |
| See HTTP traffic | Browser devtools, Fineract Swagger UI, GraphiQL (Nest, DEBUG only) |
| See SQL | Hibernate/EclipseLink SQL logging; Django `connection.queries`, `django-debug-toolbar` |
| Understand a module fast | Ask AI to *summarise* a package, then verify the summary by reading 2–3 of its files |

!!! warning "AI summaries are hypotheses"
    Ask the AI "how does X work", then **check its claims against the code**. Treat a summary you haven't checked as a rumour.

## Check yourself

- [ ] Pick any button in the Mifos web-app. Can you name the Fineract resource class and service method it ends up in?
- [ ] Pick any page on nest.owasp.org. Can you name the GraphQL query, the Strawberry node and the Django model behind it?
