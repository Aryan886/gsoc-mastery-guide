# Testing theory

## What a test is for
A test is an **executable claim about behaviour**. A good test:

1. **Fails** when the behaviour is broken (it would have caught the bug you're fixing).
2. **Passes** for the right reason (asserts the outcome, not the implementation detail).
3. Is **deterministic** (no wall-clock, random order or shared state dependence).
4. Is **readable** as a specification: *given* setup, *when* action, *then* outcome.

The fastest way to check (1): revert your fix and watch the test fail. If it doesn't, it's not testing your fix.

## The test pyramid (and why it's a trade-off)
| Level | Scope | Speed | Confidence | Fineract | Nest |
|---|---|---|---|---|---|
| Unit | one class/function, collaborators mocked | ms | low-medium | JUnit 5 + Mockito | pytest; Jest (frontend) |
| Integration | real DB / real server boundary | s–min | high | `integration-tests` via Feign client | pytest with DB; GraphQL schema tests |
| End-to-end | full system through public interface | min | highest, but flaky-prone | Cucumber E2E (`fineract-e2e-tests-*`) | Playwright (`e2e/`) |

Push each test to the **lowest level that can catch the bug**.

## Test doubles
- **Stub**: returns canned data.
- **Mock**: also verifies it was called (Mockito `verify`).
- **Fake**: a working lightweight implementation (in-memory repo).
Over-mocking tests the mocks. Mock at boundaries you don't own (HTTP APIs, clocks), not at your own domain logic.

## Time is an input
Anything date-dependent (interest, overdue, delinquency, "updated in the last 30 days") must take time as an input. Fineract's **business date** makes this possible: integration tests run steps inside `runAt(date, ...)`. In Python, inject `now` or freeze time.

## Property-based and fuzz testing
- **Property-based**: generate many inputs and check an invariant (e.g. "sum of installment principals == loan principal").
- **Fuzzing**: throw malformed/random input at a parser or endpoint to find crashes. Nest runs ClusterFuzzLite fuzz targets in CI and has a separate `fuzz` settings profile.

## Regression and flaky tests
- Every bug fix ships with a test that reproduces it.
- A test that sometimes fails is a bug in the test or in the code. Fineract's policy: rule out your change first (run at the base commit), search JIRA, file a ticket, and only propose `@Disabled` with evidence from ≥3 PRs, in a separate PR.

## Coverage
Coverage tells you what *ran*, not what was *checked*. Use it to find untested branches, never as the goal. Nest uploads coverage to Codecov; Fineract uses JaCoCo.

## Check yourself
- [ ] Write the given/when/then for "a repayment after the due date is allocated to the overdue penalty first".
- [ ] Your test passes with and without your fix. What went wrong?
- [ ] Why is a test that calls `LocalDate.now()` a future flaky test?
