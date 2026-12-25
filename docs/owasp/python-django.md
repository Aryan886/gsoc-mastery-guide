# 2 · Python & Django foundations

Nest's backend is Python ^3.13 and Django 6.1, managed with **Poetry**, linted with **Ruff**, tested with **pytest**, run in **Docker**.

## Python you must be fluent in
- **Typing**: annotations everywhere (`def update_data(text: str, *, save: bool = True) -> "Chunk | None"`), `from __future__ import annotations`, generics. Types document intent and are checked by tooling.
- **Data model**: dunder methods (`__str__`), properties, `@staticmethod`/`@classmethod`, dataclasses, enums (`TextChoices`).
- **Context managers** (`with transaction.atomic():`), **decorators** (`@lru_cache`, `@register(Project)`, `@strawberry_django.field`), **generators**.
- **Imports & packages**: absolute imports from `apps.*`; avoid circular imports (Nest uses `TYPE_CHECKING` and string annotations).
- **Docstrings**: Nest enforces Google-style docstrings (`Args:`, `Returns:`) — see `.agents/skills/python-docstrings`. Ruff config is in `ruff.toml`.
- **Async basics**: `aiohttp` and async views exist in the ecosystem; know the event loop model even if most Nest code is sync.

## Django from first principles
Django is an MVC-style framework ("MTV"): **models** (data), **views** (request handlers), **templates** (HTML). Nest is mostly an API backend, so views are GraphQL/REST, not templates.

### Request lifecycle
```text
WSGI server (gunicorn) → Django → MIDDLEWARE (security, sessions, CSRF, CORS, auth, custom)
→ URL resolver (settings/urls.py) → view (GraphQLView, Ninja API, Slack handler)
→ ORM queries → response → middleware (reverse) → client
```

### Settings with django-configurations
Settings are **classes**: `settings/base.py` defines `class Base(Configuration)`, and `local.py`, `test.py`, `e2e.py`, `fuzz.py`, `staging.py`, `production.py` subclass it. Values come from the environment via `values.Value` / `values.SecretValue` (e.g. `ALGOLIA_WRITE_API_KEY`). `AUTH_USER_MODEL = "nest.User"`. Caches use Redis (`django-redis`), queues use `RQ_QUEUES` (`django-rq`).

### Apps
A Django project is a set of **apps** (`backend/src/apps/`): `owasp`, `github`, `slack`, `ai`, `api`, `core`, `common`, `mentorship`, `nest`, `sitemap`. Each app has `models/`, `migrations/`, `admin/`, `api/`, `management/commands/`, sometimes `index/` (Algolia) and `utils`.

### Models and the ORM
```python
class Issue(GenericIssueModel):
    objects = models.Manager()
    open_issues = OpenIssueManager()          # custom manager = reusable queryset

    class Meta:
        db_table = "github_issues"
        indexes = [models.Index(fields=["-created_at"]), models.Index(fields=["number"])]
        ordering = ("-updated_at", "-state")

    summary = models.TextField(default="", blank=True)   # AI-generated summary
```
Key ORM concepts:
- **QuerySets are lazy**; they hit the DB when iterated/evaluated. Chain `filter`, `exclude`, `annotate`, `order_by`, `values`.
- **Relations**: `ForeignKey(on_delete=...)`, `ManyToManyField`, reverse accessors via `related_name`; `GenericForeignKey`/`GenericRelation` (content types) — used by the AI `Context` model to attach text to any entity.
- **N+1** and its cures: `select_related` (JOIN for FK), `prefetch_related` (second query), `only`/`defer`, `annotate(Count(...))`.
- **Bulk operations**: `bulk_create`, `bulk_update` — Nest wraps them in `BulkSaveModel.bulk_save(...)` for sync jobs.
- **Transactions**: `transaction.atomic()` blocks (sync commands wrap their loops in one).
- **Managers & mixins**: shared behaviour like `TimestampedModel` (`nest_created_at`, `nest_updated_at`) in `apps/common/models.py`.
- **Indexes**: declared in `Meta.indexes`; check with `EXPLAIN`.

### Migrations
`make migrations` → generate; `make migrate` → apply. Every model change ships with a migration, reviewed like code. Never edit applied migrations; data migrations must be reversible or explicitly irreversible; watch for locking on big tables. Conflicting migration numbers after rebasing: `make merge-migrations`.

### Management commands
`apps/*/management/commands/*.py` subclass `BaseCommand` with `add_arguments` and `handle`. Nest's **entire data pipeline** is management commands (`owasp_sync_projects`, `github_update_owasp_organization`, `ai_update_project_chunks`…), orchestrated by Make targets — see [Data pipeline](data-pipeline.md).

### Admin
`apps/*/admin/` registers models in Django admin (mounted at `/a/`). Useful for local debugging; also a security surface (staff only).

### Signals
`post_save` etc. hooks (the `mentorship` app has `signals/`). Use sparingly — they hide control flow.

## Testing with pytest
- Unit tests live in `backend/tests/unit/apps/` mirroring `backend/src/apps/` (shared fixtures in `tests/unit/conftest.py`), with `fuzz/` and `cluster-fuzz-lite/` alongside.
- Unit tests mock the ORM and external clients heavily (`unittest.mock`, `MagicMock`, `patch`) instead of using a test database — none of them use `pytest.mark.django_db`. So they're fast, but you must patch at the *import location*, not the definition location, and mock querysets realistically.
- Parametrize (`@pytest.mark.parametrize`) for tables of cases; fixtures for setup.
- Run with `make test-backend` (Docker). Coverage is uploaded to Codecov; Nest has strict coverage expectations.

## Tooling
- **Poetry** (`pyproject.toml`, `poetry.lock`) for dependencies; hashed `requirements` are generated (`make compile-requirements`).
- **Ruff** for lint + format; **pre-commit** hooks; **cspell** spell-checking (add new words to `cspell/`).
- Everything runs in containers: `make run`, `make check`, `make test`, `make check-test`. On Windows, use **WSL** (Nest explicitly doesn't support PowerShell for this).

## Check yourself
- [ ] Explain why `for p in Project.objects.all(): p.repositories.count()` is slow and fix it two ways.
- [ ] What's the difference between `values.Value` and `values.SecretValue` in django-configurations?
- [ ] You patch `apps.github.models.issue.OpenAi` vs `apps.common.open_ai.OpenAi` in a test of `Issue` — which works and why?
- [ ] How would you add a field to `Project`, expose it via the ORM, and ship the migration?
