# 5 · The command pipeline

Every state change in Fineract is a **command**. Understanding the pipeline is what separates people who can safely change Fineract from people who can't. Two implementations coexist:

| | Legacy pipeline (most code today) | Typed pipeline (FSIP-5, the future) |
|---|---|---|
| Module | `fineract-core/.../commands` | `fineract-command*` |
| Request body | raw JSON `String` → `JsonCommand` | typed `*Request` DTO |
| Routing | `@CommandType(entity, action)` + `CommandWrapper` | `Command<Request>` subclass → `CommandHandler<Req, Res>` |
| Entry | `PortfolioCommandSourceWritePlatformService.logCommandSource` | `CommandDispatcher.dispatch(command)` |
| Cross-cutting | inside `SynchronousCommandProcessingService` | **hooks** (before / after / error) |
| Reference | most of `portfolio/loanaccount` | `portfolio/paymenttype`, `infrastructure/documentmanagement` |

!!! warning "Rule from Fineract's AGENTS.md"
    In a feature whose writes already go through `CommandDispatcher`, keep to that style — **do not add legacy handlers next to it**. Where docs and reference implementations disagree, follow the reference implementations.

## Why a pipeline at all?
Because every write needs the same guarantees, which would otherwise be copy-pasted (and forgotten) in hundreds of services:

1. **Authentication & permission check** per action.
2. **Audit**: who did what, when, with which payload and result (`m_portfolio_command_source`).
3. **Maker-checker**: hold the change until approved.
4. **Idempotency**: never execute the same request twice.
5. **Retry** on transient failures (deadlocks, optimistic-lock conflicts).
6. **Hooks/webhooks** after successful commits.
7. **One transaction boundary** around the business logic.

## Tracing a legacy command: disbursing a loan

```mermaid
sequenceDiagram
    participant C as Client
    participant R as LoansApiResource
    participant P as PortfolioCommandSourceWritePlatformServiceImpl
    participant S as SynchronousCommandProcessingService
    participant H as DisburseLoanCommandHandler
    participant W as LoanDisbursementWritePlatformServiceImpl
    participant DB as DB
    C->>R: POST /v1/loans/42?command=disburse {json}
    R->>R: CommandWrapperBuilder().disburseLoanApplication(42).withJson(json).build()
    R->>P: logCommandSource(wrapper)
    P->>P: authenticatedUser · validateHasPermissionTo("DISBURSE_LOAN") · maker-checker checks
    P->>P: JsonCommand.from(json, parsed, ...)
    P->>S: executeCommand(wrapper, command, approvedByChecker)
    S->>S: resolve idempotency key · reject if already processed
    S->>DB: save initial CommandSource row
    S->>H: findCommandHandler("LOAN|DISBURSE").processCommand(command)
    H->>W: disburseLoan(loanId, command, ...)
    W->>DB: validate · load loan (user scope) · create transaction · regenerate schedule · post journal entries · raise events
    S->>DB: update CommandSource (result, status PROCESSED)
    S-->>C: CommandProcessingResult JSON
```

Step by step, with the real code:

**1. Resource** — `fineract-provider/.../loanaccount/api/LoansApiResource.java` reads the `command` query param and builds a `CommandWrapper`:

```java
} else if (CommandParameterUtil.is(commandParam, "disburse")) {
    commandRequest = builder.disburseLoanApplication(resolvedLoanId).build();
```
`CommandWrapperBuilder.disburseLoanApplication` sets `actionName = DISBURSE`, `entityName = LOAN`, the entity id and an `href`. The `(entity, action)` pair is the routing key and also forms the **permission name** (`DISBURSE_LOAN`).

**2. Logging the command source** — `PortfolioCommandSourceWritePlatformServiceImpl.logCommandSource`:
- gets the authenticated user;
- handles "checker-only" users (approve the pending command instead);
- `currentUser.validateHasPermissionTo(taskPermission)`;
- refuses a duplicate pending submission if maker-checker is on;
- parses JSON into a `JsonCommand`.

**3. Processing** — `SynchronousCommandProcessingService.executeCommand`:
- wraps the attempt in a **Resilience4j retry** (unless inside an enclosing batch transaction);
- resolves the **idempotency key** (header or generated) and throws if the request was already processed;
- saves an **initial `CommandSource`** row (the audit record);
- finds the handler via `CommandHandlerProvider`, which indexes all beans annotated `@CommandType` by `entity|action`;
- runs the handler in a transaction and records the result; registers `beforeCommit`/`afterCommit` synchronisations so results and **hook events** are only published for work that actually commits;
- on maker-checker, `RollbackTransactionNotApprovedException` rolls back the business change but keeps the command row as *pending*.

**4. Handler** — `fineract-loan/.../loanaccount/handler/DisburseLoanCommandHandler.java`:
```java
@Service
@RequiredArgsConstructor
@CommandType(entity = "LOAN", action = "DISBURSE")
public class DisburseLoanCommandHandler implements NewCommandSourceHandler {
    @Transactional
    @Override
    public CommandProcessingResult processCommand(final JsonCommand command) {
        try {
            return writePlatformService.disburseLoan(command.entityId(), command, false);
        } catch (final JpaSystemException | DataIntegrityViolationException dve) {
            dataIntegrityErrorHandler.handleDataIntegrityIssues(...);
            return CommandProcessingResult.empty();
        }
    }
}
```
Handlers are thin: translate the command into a service call and map DB integrity errors to API errors.

**5. Business logic** — `LoanWritePlatformServiceJpaRepositoryImpl.disburseLoan` delegates to `LoanDisbursementWritePlatformServiceImpl.disburseLoan`, which (in order): validates the request (`loanTransactionValidator.validateDisbursement`), loads the loan **in the user's office scope** (`loanAssembler.assembleFromInUserScope`), fires a *pre* business event, validates cashier limits, top-up rules and meeting dates, creates the disbursement `LoanTransaction`, **regenerates the repayment schedule**, handles down payments and disbursement charges, posts **journal entries** (`journalEntryPoster.postJournalEntriesForLoanTransaction`), reprocesses accruals, saves loan + installments, and fires *post* events (`LoanDisbursalBusinessEvent`, `LoanDisbursalTransactionBusinessEvent`, `LoanBalanceChangedBusinessEvent`).

That one call touches schedule, transactions, accounting and events — which is why "small" loan changes are never small.

## The typed pipeline
Reference: `fineract-core/.../portfolio/paymenttype/`.

```java
// api/PaymentTypeApiResource.java
@POST
public PaymentTypeCreateResponse createPaymentType(PaymentTypeCreateRequest request) {
    final var command = new PaymentTypeCreateCommand();
    command.setPayload(request);
    final Supplier<PaymentTypeCreateResponse> response = dispatcher.dispatch(command);
    return response.get();
}

// handler/PaymentTypeCreateCommandHandler.java
@Component
@RequiredArgsConstructor
public class PaymentTypeCreateCommandHandler
        implements CommandHandler<PaymentTypeCreateRequest, PaymentTypeCreateResponse> {
    private final PaymentTypeWriteService paymentTypeWriteService;

    @Retry(name = "commandPaymentTypeCreate", fallbackMethod = "fallback")
    @Override
    @Transactional
    public PaymentTypeCreateResponse handle(Command<PaymentTypeCreateRequest> command) {
        return paymentTypeWriteService.createPaymentType(command.getPayload());
    }
}
```

Core pieces in `fineract-command/.../command/core`: `Command`, `CommandDispatcher`, `CommandHandler`, `CommandHandlerManager`, `CommandHookBefore` / `CommandHookAfter` / `CommandHookError`, `CommandHookManager`, `CommandStore`, `CommandReplay`, `RecoverableCommandErrorClassifier`. Audit, idempotency and persistence are separate modules that plug in as **hooks** (`fineract-command-audit`, `fineract-command-idempotency`, `fineract-command-jdbc`). Validation uses Jakarta Validation annotations on the request DTOs.

Recipe for migrating a feature (from `fineract-command/REFACTORING.md` and the docs chapter `command/refactoring.adoc`):

1. Request/response DTOs in `data`.
2. A `Command<Request>` subclass in `command`.
3. A `CommandHandler<Request, Response>` in `handler` (copy the annotations of the reference handlers, including `@Retry` + fallback).
4. The REST resource injects `CommandDispatcher`, sets the payload, returns `dispatcher.dispatch(command).get()`.
5. Business services take the typed request — never `JsonCommand`.
6. The REST API must stay **100% backward compatible** (integration tests unchanged).
7. Don't use the legacy API (`NewCommandSourceHandler`, `@CommandType`, `CommandWrapper(Builder)`, `PortfolioCommandSourceWritePlatformService`, `JsonCommand`, `FromJsonHelper`).

!!! tip "This is GSoC-grade work"
    Migrating a feature to the typed pipeline is well-scoped, valuable to the project and teaches you the whole stack. Maker-checker for the new pipeline is explicitly left for a separate proposal in `refactoring.adoc` — a great topic for discussion on the dev list.

## Read requests
Reads skip the command pipeline: the resource checks the read permission (`context.authenticatedUser().validateHasReadPermission(...)`), calls a `*ReadPlatformService`, and serialises the result (legacy: `ToApiJsonSerializer` with `ApiRequestParameterHelper` for `fields=`/`template=` params; new: typed responses).

## Check yourself
- [ ] What is the permission name checked for `POST /loans/42?command=approve`, and where is it derived from?
- [ ] Why does maker-checker *execute* the command and then roll it back, instead of just storing it?
- [ ] Why are webhooks published in `afterCommit` inside an enclosing batch transaction?
- [ ] You're adding a write endpoint to `paymenttype`. Which style do you use and which classes do you create?
- [ ] List everything `disburseLoan` changes besides the loan's status.
