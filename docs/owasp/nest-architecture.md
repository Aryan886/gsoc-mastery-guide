# 3 · Nest architecture

## Repository layout
```text
Nest/
├── backend/            Django project (src/apps, src/settings, tests, make/, poetry)
├── frontend/           Next.js app (src/app, components, server, types, __tests__)
├── e2e/                Playwright end-to-end tests
├── docs/               documentation site (zensical) — architecture, API, NestBot, maintenance
├── infrastructure/     OpenTofu (Terraform-compatible) for AWS: modules + live envs
├── docker/ docker-compose/   images and local/e2e/fuzz stacks
├── make/ makefile      top-level Make targets (run, check, test, security, compliance)
├── cspell/ tools/      spell-check dictionaries, helper tools
└── .github/workflows   CI/CD, security scans, contribution checks
```

## Backend apps and what they own
| App | Owns |
|---|---|
| `owasp` | OWASP entities: `Project`, `Chapter`, `Committee`, `Event`, `Post`, `Sponsor`, `Snapshot`, board of directors (meetings, motions, votes, candidates), member profiles/snapshots, project health metrics & requirements, entity members/channels |
| `github` | mirrored GitHub data: `Organization`, `Repository`, `User`, `Issue`, `PullRequest`, `Release`, `Milestone`, `Label`, `Commit`, `Comment`, `RepositoryContributor`; GitHub App auth |
| `slack` | **NestBot**: commands (`/projects`, `/chapters`, `/gsoc`, `/contribute`, `/leaders`, `/ai`, …), events, actions, modals, shortcuts, Slack data models |
| `ai` | `Context` (text attached to any entity via generic relations) and `Chunk` (text + 1536-dim embedding); LangGraph agentic RAG; commands to (re)build contexts/chunks per entity type |
| `mentorship` | OWASP mentorship portal: programs, modules, mentors/mentees, signals |
| `api` | REST v0 (`api/rest/v0`, django-ninja), API keys (`api/rest/auth/api_key.py`), internal API key GraphQL queries/mutations |
| `core` | cross-cutting API endpoints (Algolia search proxy, CSRF token, status), prompts, validators |
| `common` | base models (`TimestampedModel`, `BulkSaveModel`), Algolia `IndexBase`, OpenAI wrapper, geocoding, utils |
| `nest` | the Nest `User` (`AUTH_USER_MODEL`), Nest-specific API (auth mutations etc.) |
| `sitemap` | SEO sitemaps |

## Entry points (`settings/urls.py`)
| Path | Handler | Notes |
|---|---|---|
| `/graphql/` | Strawberry `GraphQLView` | wrapped in `csrf_protect`; GraphiQL only when `DEBUG` |
| `/api/v0/` | django-ninja `NinjaAPI` | public REST API, API-key auth, throttling, pagination |
| `/idx/` | `algolia_search` | backend proxy for Algolia search, CSRF-protected |
| `/csrf/` | `get_csrf_token` | frontend fetches a token before mutations |
| `/status/` | health check | |
| `/a/` | Django admin | staff |
| `/owasp/` | internal OWASP views | |
| `/django-rq/` | queue dashboard | |
| `/integrations/slack/{commands,events,interactivity}/` | `slack_request_handler` | only when the Slack app is configured |

## The two APIs
**GraphQL** (internal, for the Nest frontend) — schema assembled in `settings/graphql.py` from per-app `Query`/`Mutation` mixins (`OwaspQuery`, `GithubQuery`, `MentorshipQuery`, `ProgramQuery`, `ModuleQuery`, `ApiKeyQueries`; mutations from `api`, `mentorship`, `nest`, `owasp`), with extensions for depth limiting, disabling introspection and the `DjangoOptimizerExtension`. Details in [GraphQL](graphql.md).

**REST v0** (public) — `apps/api/rest/v0/__init__.py` mounts routers (`/projects`, `/chapters`, `/committees`, `/events`, `/issues`, `/members`, `/milestones`, `/organizations`, `/releases`, `/repositories`, `/snapshots`, `/sponsors`, `/board/...`) on a `NinjaAPI` with `ApiKey` auth, `AuthRateThrottle` and `RouterPaginated`. Pydantic-style schemas define responses; it publishes OpenAPI/Swagger.

## Auth
- Users log in with **GitHub OAuth** through the frontend (NextAuth). The frontend then calls the `githubAuth(accessToken)` GraphQL mutation (`apps/nest/api/internal/mutations/user.py`): the backend verifies the token with GitHub, finds or creates the Nest `User`, and calls Django's `login()` to start a **session cookie**. Later mutations ride on that session and are CSRF-protected; `logoutUser` clears it.
- Staff-only and role-specific features (project health dashboard, mentorship portal for mentors/project leaders) are gated by permissions — see `CONTRIBUTING.md` "Local Access to Internal Dashboards" for how roles are granted locally.
- Public REST uses **API keys** managed by users (GraphQL `ApiKeyQueries`/mutations).

## Search: Algolia
Each searchable model has an index class registered with `@register(Model)` (e.g. `apps/owasp/index/registry/project.py`: `ProjectIndex`, `index_name = "projects"`, fields like `idx_name`, `idx_stars_count`, `idx_health_score`…). Models expose `idx_*` properties that compute the indexed values. `make index-data` pushes data; `/idx/` proxies queries; synonyms live in `index/synonyms`. Understand the trade-off: search reads come from Algolia, not PostgreSQL, so index freshness depends on the pipeline.

## Caching and background work
- **Redis** via `django-redis` for caching (and GraphQL/API response caching patterns).
- **django-rq** queues for background jobs; dashboard at `/django-rq/`.
- Long-running syncs are **management commands**, not request handlers.

## Observability
Sentry on backend (`sentry-sdk[django]`) and frontend (`sentry.server.config.ts`, `instrumentation*.ts`); Lighthouse CI for frontend performance.

## A request, end to end
"Open a project page on nest.owasp.org":
1. Next.js route `frontend/src/app/projects/[projectKey]/` renders; an Apollo query (typed by GraphQL Codegen) asks `project(key: ...)` for fields.
2. `POST /graphql/` → Strawberry resolves `OwaspQuery.project` → `ProjectNode` fields; `DjangoOptimizerExtension` + `prefetch_related` declarations shape SQL.
3. Data comes from tables filled by the sync pipeline (`owasp_projects`, `github_repositories`, `github_issues`…).
4. Search boxes on the same page call `/idx/` → Algolia.

## Check yourself
- [ ] Which app would you put a "chapter meeting attendance" feature in, and which existing models would it relate to?
- [ ] Why is `/graphql/` CSRF-protected but `/api/v0/` uses API keys instead?
- [ ] A project's star count is stale on the search page but correct on the detail page. What's the likely cause?
