# How to drive AI like an engineer

An AI coding agent is a fast, tireless junior who has read every public repo but has **never met your maintainers, never seen your bug, and has no stake in being right**. Your job is to supply what it lacks.

## What the AI is bad at (so you must be good at it)

| AI weakness | What you must bring | Where in this guide |
|---|---|---|
| Doesn't know the *business rule* | Domain knowledge: why a loan's interest is recalculated, why a GraphQL resolver must not N+1 | [Finance 101](../mifos/finance-101.md), [Nest architecture](../owasp/nest-architecture.md) |
| Picks the *nearest* pattern, not the *current* one | Knowing which of two coexisting styles is the future (Fineract's legacy vs typed command pipeline) | [Command pipeline](../mifos/command-pipeline.md) |
| Fixes the symptom where it shows up | Tracing a request end to end and fixing at the right layer | [Reading codebases](reading-codebases.md) |
| Writes tests that pass, not tests that *prove* | Test design: what would fail if the bug came back? | [Testing theory](../foundations/testing.md) |
| Ignores invisible constraints | Migrations that lock tables, permissions rows, i18n keys, licence headers, signed commits | Each repo's contributing chapter |
| Can't judge scope | "Smallest change that is correct and consistent" | Below |

## The loop

```mermaid
flowchart TD
    U[Understand the problem<br/>reproduce it yourself] --> L[Locate: trace the request,<br/>find the owning module]
    L --> S[Specify: write the failing test<br/>or exact acceptance criteria]
    S --> G[Generate: let AI draft the change<br/>with repo conventions loaded]
    G --> R[Review the diff line by line<br/>as if you were the maintainer]
    R -->|something you can't explain| L
    R --> V[Verify: run the real suite,<br/>run the app, check edge cases]
    V --> P[PR: explain why, not just what]
```

### 1. Understand before you prompt
Reproduce the bug or walk through the feature in the running app (Mifos demo / local Nest). Write in one sentence what is wrong and what correct looks like. If you can't write that sentence, the AI will invent one for you.

### 2. Locate the owning code
Trace UI → API → service → domain → DB (see [Reading codebases](reading-codebases.md)). Decide **which layer owns the rule**. Example: a wrong interest amount shown in the web-app is almost never a web-app bug — it's computed by Fineract.

### 3. Specify with a test
A failing test is the most precise prompt you can give. It pins the behaviour, and it's the thing a reviewer looks at first.

### 4. Generate with context loaded
Both repos ship agent instructions — load them first:

- Fineract: `AGENTS.md`, `.agents/skills/fineract-testing/SKILL.md`, `.agents/skills/fineract-database/SKILL.md`, and `fineract-command/REFACTORING.md`.
- web-app: `AGENTS.md`, `skills/SKILL.md`, `AI.md`.
- Nest: `CONTRIBUTING.md`, `.agents/skills/python-docstrings`.

Prompt with constraints, not wishes: *"Follow the typed `CommandHandler` style used in `portfolio/paymenttype`. Do not add a `NewCommandSourceHandler`. Add a Liquibase changeset in the loan module tree with the next free number."*

### 5. Review like a maintainer
For every hunk ask:

- Can I explain **why** this line exists?
- Is this the **smallest** change that fixes it?
- Does it match how the repo **already** does this (naming, layering, error handling)?
- What **else** calls this code? What breaks for them?
- Did it touch files that have nothing to do with the issue? (Revert them.)

### 6. Verify for real
Compiling is not verifying. Run the tests you added *and* the neighbouring suite. Run the app. Fineract's own testing skill says it bluntly: compiling and `spotlessCheck` are not verification.

### 7. Write the PR for a human
Problem → root cause → fix → how you verified → screenshots/logs. Link the issue/ticket. Disclose AI use where required: Fineract asks for an `Assisted-By:` trailer in commit messages and holds *you* accountable for correctness, safety, performance and maintainability; OWASP **requires** an "LLM Usage Considerations" section in GSoC proposals, and undisclosed or unreviewed AI output gets proposals dismissed.

## Anti-patterns that get contributors ignored

- **Shotgun PRs**: ten tiny cosmetic PRs across modules you don't understand.
- **AI-written PR descriptions** that restate the diff and claim tests that weren't run.
- **Fixing the test instead of the code** (or deleting the assertion).
- **Arguing with review** using AI-generated justifications.
- **Unassigned work**: Nest auto-closes PRs for issues you aren't assigned to; Mifos needs a Jira ticket per PR.

## Check yourself

- [ ] For your last PR, can you explain every changed line without looking at the AI chat?
- [ ] Can you name the layer that *owns* the behaviour you changed, and why it's that layer?
- [ ] Would your test fail if someone reverted your fix?
