# 5 · The data pipeline

Nest is, at heart, an **aggregator**: most of what it shows is synced from owasp.org and GitHub, enriched (sometimes by AI), aggregated into metrics, and indexed for search. Understanding the pipeline explains most bugs ("why is this number stale/wrong?") and most performance work.

## The stages (from `backend/make/data.mk`)
```text
backend-data-sync = update → enrich → index

update:
  owasp-sync-projects            # owasp.org project catalogue → Project
  owasp-sync-chapters
  owasp-sync-committees
  github-update-owasp-organization   # OWASP GitHub org repos → Repository, Issue, PR, Release, User ...
  github-add-related-repositories
  github-update-related-organizations
  github-update-users
  owasp-aggregate-projects       # roll repository stats up to projects
  owasp-aggregate-entity-contributions
  owasp-aggregate-member-contributions
  owasp-update-events
  owasp-sync-posts

enrich:
  github-enrich-issues           # AI summaries / hints on issues
  owasp-enrich-chapters | committees | events | projects

index:
  index-data                     # push idx_* fields to Algolia
```
Other commands cover project health (`owasp_update_project_health_metrics`, `..._requirements`, `..._scores`), snapshots and emails (`owasp_create_snapshot`, `owasp_process_snapshots`, `owasp_send_snapshot_emails`), board activity/candidates, sponsors, leaders, AI contexts/chunks (`ai_update_*`).

## Anatomy of a sync command
`apps/owasp/management/commands/owasp_sync_projects.py`:

```python
class Command(BaseCommand):
    help = "Sync OWASP projects from owasp.org."

    def add_arguments(self, parser):
        parser.add_argument("--offset", default=0, required=False, type=int)   # resumable

    def handle(self, *args, **options):
        records = OwaspApiClient().list_projects()       # external source
        if records is None:
            return                                       # fail safe, don't wipe data
        with transaction.atomic():                        # all-or-nothing
            self.sync_records(records, options["offset"])
```
Patterns to reuse:
- **Fetch → normalise → upsert.** Models expose `update_data(...)`-style class methods that create-or-update from source data, and `bulk_save` for batching.
- **Idempotent**: running twice yields the same state.
- **Resumable** via `--offset`.
- **Transactional** writes per batch.
- **Defensive** on missing/partial upstream data (return early rather than delete).

## External API realities
- **GitHub API**: rate limits (primary and secondary), pagination, ETags/conditional requests, GitHub App installation tokens (`github_get_installation_id`, `apps/github/auth.py`), PyGithub client. Large orgs mean thousands of calls; design for partial failure and retries with backoff.
- **owasp.org**: project metadata comes from OWASP's site/catalogue (`OwaspApiClient`, `apps/owasp/api_client.py`) and repository files; parsers in `apps/owasp/parsers`.
- **Slack**: messages and channels for NestBot and AI context.
- **OpenAI**: summaries and embeddings, so cost, latency and rate limits apply.

## Aggregation and health metrics
`ProjectHealthMetrics` snapshots per project (stars, forks, contributors, open issues/PRs, release recency, activity…) are computed, then scored against `ProjectHealthRequirements` per project level: each satisfied requirement adds its weight (`owasp_update_project_health_scores`). These scores feed the staff **project health dashboard** and the `idx_health_score` search field.

Theory you need: time series snapshots vs current state, idempotent daily aggregation, weighting and normalisation, and why "missing activity without a start date" must be treated differently from "zero activity" (the command has an explicit helper for it).

## Local data
You don't run the full sync locally. `make load-data` loads a published database dump (`fetch-nest-dump`); `make index-data` populates your Algolia app if configured; `make sync-data` runs the whole pipeline, which needs a GitHub token and other keys (see `CONTRIBUTING.md`, "GitHub Data Fetch").

## Where contributions happen here
- Making commands faster (bulk operations, fewer API calls, incremental sync by `updated_at`).
- Correctness of aggregation and metrics.
- New data sources (e.g. new board or event data) with tests that mock the external client.
- Observability: logging and metrics for long jobs.

## Check yourself
- [ ] `github-update-owasp-organization` hits a secondary rate limit after 3,000 repos. How should the command behave, and how would you rerun it?
- [ ] Why does `owasp_sync_projects` return early when `list_projects()` returns `None` instead of syncing an empty list?
- [ ] A project's health score didn't change after a new release. Trace which commands must have run.
