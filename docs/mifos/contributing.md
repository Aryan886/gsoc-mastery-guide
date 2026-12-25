# 12 · Contributing like a maintainer

## Two projects, two rulebooks

| | `apache/fineract` | `openMF/web-app` (and other openMF repos) |
|---|---|---|
| Governance | Apache Software Foundation; committers/PMC | Mifos Initiative |
| Discussion | dev mailing list (`dev@fineract.apache.org`), Matrix chat | Mifos Slack |
| Tracker | Apache JIRA (`FINERACT-NNNN`) | Mifos Jira (`WEB-`, `MXWAR-`, `MM-`, …) |
| Base branch | `develop` | `dev` |
| PR title | `FINERACT-NNNN: Add ...` (imperative) | `WEB-NNNN: Description` |
| Commits | GPG-signed; keep functional commits separate; merged with a merge commit | one squashed commit; branch `WEB-NNNN-desc` |
| AI disclosure | `Assisted-By: <tool-model-version>` trailer; you own correctness | load `AGENTS.md`/`SKILL.md`; you own correctness |
| Must pass | Spotless, Checkstyle, SpotBugs, RAT, tests on 3 DBs, Liquibase checks, API backward-compat | lint (eslint/stylelint/prettier/htmlhint), Jest, headers, translations |
| Review | approval from a Fineract committer | Mifos maintainers |

## Finding work that matters (not "mindless PRs")
1. **Use the product.** Run Fineract + web-app locally (Docker compose files in the Fineract repo include `docker-compose-web-app.yml`) and walk through a full loan lifecycle. Bugs you find yourself are unclaimed.
2. **Read feature specs** in `fineract-doc/src/docs/en/chapters/features/` and check the implementation/tests against them.
3. **Typed command migration** (FSIP-5): pick a small, non-critical feature still on the legacy pipeline; follow `fineract-command/REFACTORING.md`; discuss on the dev list first.
4. **Test gaps**: missing Feign/Cucumber coverage for documented behaviour.
5. **API contract gaps**: fields missing from `*ApiResourceSwagger` classes break generated clients (web-app, React app, mobile all depend on them).
6. **Cross-repo bugs**: a UI bug whose root cause is in Fineract — fix it in the right repo and link both tickets. This demonstrates exactly the backend understanding mentors look for.
7. **Review others' PRs.** Anyone can review Fineract PRs. Thoughtful reviews get you noticed faster than tiny PRs.

## A PR description template
```markdown
## Problem
What is wrong / missing, with a link to the ticket. How to reproduce.

## Root cause
Where and why (class, method, rule). For UI: is it UI or backend?

## Change
What you changed and why this layer. Alternatives considered.

## Verification
- Tests added: <names>; they fail without the fix.
- Suites run: unit / Feign integration (PostgreSQL) / Cucumber feature X.
- Manual: steps + before/after screenshots (UI).

## Notes
Migration? Permissions/seed rows? Backward compatibility? AI assistance disclosed.
```

## Shaping a GSoC proposal for Mifos
- Mifos GSoC projects span Fineract, web apps, mobile (Kotlin Multiplatform) and AI/MCP tooling. Whatever the project, show you understand the **Fineract API and domain** it depends on.
- Strong proposals: (1) cite real classes, endpoints and tickets; (2) break work into milestones each ending in a merged PR; (3) include a test strategy; (4) name risks (backward compatibility, migrations on large tables, maker-checker, multi-DB support); (5) show prior merged contributions in the same area.
- Talk to mentors **early** on Slack/mailing list; proposals that surprise mentors rarely win.

## Etiquette
- Ask to be assigned / announce the ticket you're taking; don't duplicate open PRs.
- Keep PRs small and focused; rebase on the base branch, don't merge it in repeatedly.
- Respond to every review comment; don't argue with AI-generated text.
- Don't ping individuals for reviews repeatedly; Fineract asks you to use the mailing list if unsure whom to ask.

## Check yourself
- [ ] Find one open FINERACT JIRA issue and one WEB ticket. For each: which layer owns the fix, which tests prove it, which conventions apply?
- [ ] Draft the "Root cause" section for a bug you found yourself.
