# 9 · Contributing & GSoC

## Nest's workflow is strict and automated. Follow it exactly
From `CONTRIBUTING.md` and `.github/workflows/check-contribution.yaml`:

1. **Find or create an issue**, then **get assigned**. A bot (`check-contribution-action`) **closes PRs** whose referenced issue isn't assigned to you, that don't reference an issue, or whose commits lack **sign-off** (`git commit -s`) or a **cryptographic signature** (GPG/SSH).
2. Branch from an up-to-date `main` (`git fetch upstream && git merge upstream/main`, or rebase).
3. Make the change **with tests**. Keep unrelated files out.
4. Run **`make check-test` locally**. This is required; the guide warns you won't be assigned new issues if you skip it. If you changed the GraphQL schema or operations, also run `make graphql-codegen` with Nest running.
5. Push and open a **draft PR**. Wait for automated checks.
6. Resolve **all CodeRabbit and SonarQube comments**, *then* mark it **ready for review**.
7. Request maintainer review, address comments (back to draft while you work), and make sure CI is green.

Environment: Docker + GNU Make 4+ + Bash. On Windows use **WSL** and clone *inside* the Linux filesystem, not under `/mnt/c`. PowerShell setups aren't supported.

## Getting productive locally
```bash
make run              # start the stack (backend, frontend, db, cache…)
make load-data        # load the published data dump
make index-data       # (optional) Algolia, if you configured keys
make create-superuser # Django admin at /a/
make check-test       # everything that CI checks first
```
Optional setups in `CONTRIBUTING.md`: GitHub OAuth app (login), GitHub data fetch (token), NestBot development (Slack app + tunnel), local access to staff dashboards / mentorship portal.

## Choosing work that builds a GSoC case
Look at what 2026 GSoC projects were about. They show what maintainers value:

- **Performance & reliability**: GraphQL N+1 fixes with DataLoaders, CI/CD and Docker refactors.
- **Community features**: OWASP Pulse (near-real-time activity feed), contributor recognition, community snapshots (proactive notifications), board activity and candidate-verification framework.
- Plus ongoing: NestBot/AI quality, mentorship portal, project health metrics, REST API coverage, accessibility and test coverage.

Good first steps, in rising order of value:
1. `good first issue` items, to learn the workflow.
2. Test-coverage and accessibility issues in an area you want to own.
3. A measurable performance fix (before/after query counts or latency).
4. A small feature end to end (model → migration → GraphQL → frontend → tests).
5. Reviewing others' PRs and triaging issues in your chosen area.

**Focus on one area** (e.g. GraphQL performance, the AI/NestBot stack, or the mentorship portal). Depth in one area beats ten scattered PRs, and it gives you the authority to write that area's proposal.

## OWASP GSoC rules you must know
- Ideas are collected per project on the OWASP GSoC ideas page (2027 ideas are being gathered now, via PRs to `OWASP/www-community`). Proposals go to the project's mentors, and OWASP distributes its slots across projects.
- **AI/LLM usage guidelines** (OWASP GSoC): AI may help with clarity and code assistance, but substantial generated code or documents without thorough review are prohibited. You **must disclose** usage in a proposal section titled **"LLM Usage Considerations"**. You are responsible for originality and integrity, and non-compliance has consequences.
- Talk to mentors on OWASP Slack (Nest has its own channels; the mentors are listed in `MENTORS.md`) **before** writing the proposal.

## Proposal skeleton
```markdown
# <Title>: <one-line outcome>

## About me / prior contributions
Links to merged Nest PRs, reviews, issues, grouped by area.

## Problem
Current behaviour with evidence (query counts, screenshots, issue links).

## Proposed solution
Architecture: models, GraphQL schema changes, commands/jobs, frontend, infra.
Data flow diagram. Alternatives considered.

## Security considerations
Threat model (STRIDE) of the new surface; authz rules; rate limits; data exposure.

## Testing & quality plan
Unit (pytest/Jest), e2e (Playwright), fuzz targets, coverage, performance budgets.

## Milestones
Each 1–2 weeks, each ending in a mergeable PR. Buffer week. Documentation.

## Risks
External APIs, rate limits, migrations, scope creep, and how you'll handle them.

## LLM Usage Considerations
Which tools, for what, how you reviewed and verified the output.
```

## Etiquette
- Don't ask "can I work on this?" on ten issues. Ask on one, deliver, then take the next.
- Don't open PRs for unassigned issues. They get auto-closed.
- Keep PR descriptions factual: what, why, how tested, screenshots.
- Answer bot comments seriously. Maintainers read them too.

## Check yourself
- [ ] Your PR was auto-closed within a minute. List the four possible reasons.
- [ ] Pick a Nest area and write the "Problem" section of a proposal with real evidence from the code.
