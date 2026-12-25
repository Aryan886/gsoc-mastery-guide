# 4 · GraphQL with Strawberry

Read the GraphQL section of [HTTP, REST & GraphQL](../foundations/http-rest-graphql.md#graphql) first.

## Strawberry in one page
Strawberry is a **code-first** GraphQL library: Python classes with type hints *are* the schema.

```python
@strawberry.type
class Query(ApiKeyQueries, GithubQuery, MentorshipQuery, ModuleQuery, OwaspQuery, ProgramQuery):
    """Schema queries."""

schema = strawberry.Schema(query=Query, mutation=Mutation, extensions=[...])
```

- `@strawberry.type` → GraphQL object type; `@strawberry.field` → field with a resolver.
- `@strawberry.input` → input types for mutations; `@strawberry.mutation`.
- Python `snake_case` is exposed as GraphQL `camelCase` automatically.
- Nest composes the root `Query`/`Mutation` from per-app mixins (`settings/graphql.py`).

## strawberry-django: types from models
```python
@strawberry_django.type(
    Project,
    fields=["contributors_count", "created_at", "forks_count", "id", "is_active",
            "level", "name", "open_issues_count", "stars_count", "summary", "type"],
)
class ProjectNode(GenericEntityNode):
    @strawberry_django.field
    def contribution_stats(self, root: Project) -> strawberry.scalars.JSON | None:
        return deep_camelize(root.contribution_stats)

    @strawberry_django.field(prefetch_related=["health_metrics"])
    def health_metrics_list(self, root: Project, limit: int = 30) -> list[ProjectHealthMetricsNode]:
        if (normalized_limit := normalize_limit(limit, MAX_LIMIT)) is None:
            return []
        return list(reversed(root.health_metrics.order_by("-nest_created_at")[:normalized_limit]))
```
(from `apps/owasp/api/internal/nodes/project.py`)

Things to notice:
1. **Explicit field allow-list** (`fields=[...]`) — model fields aren't exposed by accident. That's an access-control decision.
2. **`prefetch_related` hints** on fields so the optimizer can batch related loads.
3. **Limits are normalised and capped** (`normalize_limit(limit, MAX_LIMIT)`) — untrusted input can't request a million rows.
4. Resolvers take `root` (the model instance) and return nodes, not raw dicts.

## Organisation per app
```text
apps/owasp/api/internal/
├── nodes/        ProjectNode, ChapterNode, ... (output types)
├── queries/      OwaspQuery pieces: project.py, chapter.py, ... (root fields)
├── mutations/    OwaspMutations, CertificateMutation, ...
├── filters/      strawberry-django filters
├── ordering/     ordering inputs
├── permissions/  permission classes (e.g. project_health_metrics.py)
└── views/        non-GraphQL internal views
```
Copy this layout when adding features.

## Performance: N+1 and the optimizer
- `DjangoOptimizerExtension` inspects the query AST and adds `select_related`/`prefetch_related`/`only` automatically for model fields.
- Custom resolvers that touch relations need hints (`prefetch_related=[...]`, `select_related=[...]`) or DataLoaders — otherwise each node triggers its own query.
- Measure: log queries (`django.db.backends` logger) or count them in tests with `assertNumQueries`-style helpers; before/after numbers make a convincing PR.
- Slicing inside a resolver (`[:limit]`) after `order_by` on a prefetched relation can defeat the prefetch — know when the optimizer can and can't help.

## Security controls in the schema
- `QueryDepthLimiter` caps nesting depth.
- `DisableIntrospection` outside development.
- Permission classes on sensitive fields and mutations, e.g. `@strawberry.mutation(permission_classes=[IsAuthenticated])` on the API-key mutations (`apps/api/internal/mutations/api_key.py`), plus app-specific classes such as `apps/owasp/api/internal/permissions/project_health_metrics.py`.
- CSRF protection on the `/graphql/` view for cookie-authenticated mutations.
- Input validation in mutations (lengths, enums, ownership checks).

## Frontend contract: codegen
The frontend's TypeScript types are **generated** from the schema and its operations (`frontend/graphql-codegen-config.ts`) into `frontend/src/types/__generated__/`. Codegen introspects a **running** backend, so it is *not* part of `make check`, `make test` or CI. If you change the schema or an operation, run `make graphql-codegen` with Nest running (`make run`) and commit the regenerated files. Nobody else will catch stale types, so this is on you.

## Recipe: adding a field safely
1. Add/confirm the model field (+ migration) or a computed property.
2. Expose it on the node (allow-list or `@strawberry_django.field` resolver).
3. Add prefetch/select hints if it touches relations; cap any `limit`.
4. Decide who may see it — public or permission-gated?
5. Unit-test the resolver (mocked root) and, if relevant, the query count.
6. Update the frontend operation, run codegen, update UI + Jest tests.

## Check yourself
- [ ] Why does Nest list node fields explicitly instead of exposing all model fields?
- [ ] Write a query that would be dangerous without depth limiting.
- [ ] A new `recentPullRequests` field makes the projects list 40× slower. Diagnose and fix.
