# 10 · Testing Fineract

Condensed from `.agents/skills/fineract-testing/SKILL.md` and `fineract-doc/.../chapters/testing/`. Read those before your first test PR.

## Choose the suite
| Suite | Lives in | Needs a running server | When |
|---|---|---|---|
| Unit | `<module>/src/test/java` | no | pure logic: calculators, validators, processors |
| Cucumber in `fineract-provider` | `fineract-provider/src/test/resources/features` | no | provider-level behaviour (run `./gradlew :fineract-provider:cucumber` — `test` doesn't run them) |
| Integration (Feign) | `integration-tests` | **yes** | API behaviour end to end |
| Two-factor / OAuth2 | `twofactor-tests`, `oauth2-tests` | yes, in that auth mode | auth flows |
| Cucumber E2E | `fineract-e2e-tests-runner` (features) + `fineract-e2e-tests-core` (steps) | yes | business scenarios, events |

**The build never starts a server.** Start one (Docker stack in `CONTRIBUTING.md`) before any "yes" suite.

## Unit tests
- JUnit 5 + Mockito (`@ExtendWith(MockitoExtension.class)`). JUnit 4 tests silently don't run (vintage engine excluded).
- Code that reads tenant or business date needs the thread context: set it in `@BeforeEach`, `ThreadLocalContextUtil.reset()` in `@AfterEach`.
- `Money` needs the tenant rounding mode: `MoneyHelper.initializeTenantRoundingMode(...)` and `MoneyHelper.clearCacheForTenant(...)`.
- `assertThrows`, not `@Test(expected=...)`; let other exceptions propagate.
- `./gradlew :<module>:test --tests <ClassName>`

## Integration tests (Feign)
- Extend the right base: `FeignLoanTestBase`, `FeignSavingsTestBase`, `FeignWorkingCapitalTestBase`, `FeignDepositTestBase` (or `FeignIntegrationTest`) in `integration-tests/.../client/feign/`.
- Lifecycle extensions close/reject every open account before and after each test → **create accounts inside each test**, not in `@BeforeAll`.
- Don't reuse the base's `@BeforeAll` method names (`setupHelpers`, …) — you'd hide them.
- Make calls through `FeignCalls` (`ok`, `executeVoid`, `fail`, `failVoid`) and assert **exact status and error code** on failures.
- **Never import REST Assured** — a Checkstyle rule (`FeignNoRestAssured`) fails the build.
- Missing field in the generated model? Add it to the `*ApiResourceSwagger` class and regenerate clients. Never work around it in the test.
- Date-dependent steps go inside `runAt(date, ...)`.
- Tests must be self-contained and undo global configuration changes: CI shards classes across PostgreSQL, MySQL and MariaDB.
- Read rules **IT-01…IT-20** in `integration-feign.adoc`.

## Cucumber E2E
- Features under `fineract-e2e-tests-runner/src/test/resources/features`, steps under `fineract-e2e-tests-core/.../test/stepdef`.
- Fresh DB: run once with `INITIALIZATION_ENABLED=true` to create expected products/charges; enable the business date.
- Run one feature: `../gradlew cucumber -Pcucumber.features="src/test/resources/features/<Name>.feature"`. A tag filter matching nothing reports `0 scenarios` and exits 0 — read the summary.
- Event assertions need `EVENT_VERIFICATION_ENABLED=true` and ActiveMQ.
- `@TestRailId:C<number>` only for existing TestRail cases.

## Verification discipline
1. Run the tests you added/changed **against a server**. Compiling and `spotlessCheck` are not verification.
2. If something fails, run it at the **base commit** before blaming your change.
3. Check for **skipped** tests (Testcontainers tests skip without Docker).
4. `UP-TO-DATE` / `FROM-CACHE` means nothing ran → `--rerun-tasks`.
5. Before pushing: `./gradlew spotlessApply` and the quality checks you touched (Checkstyle, Spotless, SpotBugs, RAT licence headers, Javadoc).

## A good first test contribution
Pick a loan feature spec in `fineract-doc/.../features/`, find a scenario it describes that has no Cucumber/Feign coverage, and write it. You'll learn the domain, the test infrastructure and the review culture in one PR.

## Check yourself
- [ ] Your unit test of a schedule calculator throws a `NullPointerException` from `MoneyHelper`. What did you forget?
- [ ] Why must accounts be created inside each test method?
- [ ] Your Feign test needs a field the generated client lacks. What's the correct fix?
