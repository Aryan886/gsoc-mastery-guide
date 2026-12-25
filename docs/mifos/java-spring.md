# 3 · Java & Spring foundations

Just enough Java ecosystem theory to read any Fineract class and know what happens when it runs. Fineract `develop` uses a **Java 25 toolchain**, **Spring Boot 4.1**, **Jersey** (JAX-RS) for REST, **EclipseLink** as the JPA provider, **Gson** for JSON in the legacy layer, **Lombok**, and **Gradle**.

## The JVM and the build
- Java source → bytecode (`.class`) → runs on the JVM. Classes are packaged into JARs; Fineract ships a Spring Boot executable JAR (and a WAR).
- **Gradle** builds the multi-module project. `settings.gradle` lists the modules (`fineract-core`, `fineract-loan`, …); each has a `build.gradle` and a `dependencies.gradle`.

```bash
./gradlew :fineract-loan:test --tests LoanFooTest   # one test class in one module
./gradlew spotlessApply                              # auto-format (required)
./gradlew :fineract-provider:bootRun                 # run the server
```

- Modern Java you'll see: `record` types for DTOs, `var`, switch expressions, `Optional`, streams, sealed types, text blocks.

## Dependency injection and the Spring container
**Inversion of control**: classes don't construct their collaborators; a container does and passes them in.

```java
@Service                       // "Spring, manage an instance of this"
@RequiredArgsConstructor       // Lombok: constructor for all final fields
public class DisburseLoanCommandHandler implements NewCommandSourceHandler {
    private final LoanWritePlatformService writePlatformService;   // injected
    ...
}
```

- **Beans** are objects managed by the `ApplicationContext`. Stereotypes: `@Component`, `@Service`, `@Repository`, `@Configuration` + `@Bean` methods.
- **Constructor injection** (final fields + `@RequiredArgsConstructor`) is the Fineract convention.
- **Interfaces + implementations**: `LoanWritePlatformService` / `...ServiceJpaRepositoryImpl`. Lets modules override implementations (custom modules) and makes mocking easy.
- **Conditional beans / auto-configuration**: modules register beans in `starter` configuration classes (e.g. `PaymentTypeConfiguration`) and can be switched on or off with properties.

## Proxies and AOP — why annotations "do things"
`@Transactional`, `@Retry`, `@PreAuthorize`, caching… work because Spring wraps your bean in a **proxy** that runs extra logic before/after your method.

!!! danger "The self-invocation trap"
    Calling `this.otherMethod()` from inside the same bean **bypasses the proxy**, so `@Transactional` on `otherMethod` is ignored. Many "why didn't it roll back?" bugs are this.

## Transactions in Spring
- `@Transactional` on a method: open a DB transaction before, commit after, **roll back on unchecked (`RuntimeException`) exceptions** by default.
- **Propagation**: `REQUIRED` (join existing or start one — the default), `REQUIRES_NEW` (suspend outer, start a new one — used for things that must persist even if the outer fails, like audit/error records).
- `TransactionSynchronizationManager.registerSynchronization(...)` runs code `beforeCommit`/`afterCommit`. Fineract's command processor uses `afterCommit` to fire webhooks only for committed work and `beforeCommit` to remember results.

## JPA (with EclipseLink)
- `@Entity` classes map to tables; `@Id`, `@Column`, `@ManyToOne(fetch = LAZY)`, `@OneToMany(mappedBy = ...)`.
- The **persistence context** tracks loaded entities; changes are flushed at commit (*dirty checking*). You often modify an entity and never call `save`.
- **Repositories**: Spring Data interfaces (`PaymentTypeRepository extends JpaRepository<PaymentType, Long>`) generate queries.
- **Static weaving**: EclipseLink enhances entity bytecode at build time (Fineract has `static-weaving.gradle` and `STATIC_WEAVING.md`) for lazy loading and change tracking.
- **Fineract rules**: new relationships must be `LAZY`; never Lombok `@Data` on entities (breaks lazy loading and equality); use `@Getter/@Setter/@NoArgsConstructor`.
- **Optimistic locking** via `@Version` columns; conflicts surface as optimistic lock exceptions that the command pipeline knows how to retry or report.

## JDBC for reads
Fineract's read services frequently use `JdbcTemplate` with hand-written SQL and `RowMapper`s, because list/report screens need specific columns and joins without hydrating entity graphs. Database-specific SQL goes through `DatabaseSpecificSQLGenerator`. Newer code also uses QueryDSL (`fineract-querydsl`).

## JAX-RS (Jersey) for REST
Fineract's REST layer is JAX-RS, not Spring MVC:

```java
@Path("/v1/paymenttypes")
@Component
public class PaymentTypeApiResource {
    @POST
    @Consumes(MediaType.APPLICATION_JSON)
    @Produces(MediaType.APPLICATION_JSON)
    @Operation(summary = "Create a Payment Type")         // OpenAPI/Swagger
    public PaymentTypeCreateResponse createPaymentType(PaymentTypeCreateRequest request) { ... }
}
```

`@Path`, `@GET/@POST/@PUT/@DELETE`, `@PathParam`, `@QueryParam("command")`, `@Context UriInfo`. Swagger annotations (`@Operation`, `@Parameter`, `@RequestBody`) feed the OpenAPI document. Legacy resources take a raw JSON `String` body; new ones take typed DTOs.

## Spring Security
A **filter chain** runs before your resource. Fineract's `TenantAwareBasicAuthenticationFilter` reads the tenant (`Fineract-Platform-TenantId` header), authenticates (Basic, or OAuth2 when configured), and sets up the thread context. Two-factor and OAuth2 modes have their own test suites.

## Lombok, logging, errors (house rules)
From `CONTRIBUTING.md`:

- `@RequiredArgsConstructor` on services, `@Slf4j` for logging, `@Data` only for simple DTOs, never `@SneakyThrows`.
- SLF4J with placeholders (`log.error("Failed {}", id, e)`), never `System.out`/`printStackTrace`. Validation errors are *not* logged as errors.
- Catch to rethrow with cause or to log — never swallow. Never catch `NullPointerException`.
- Tests: JUnit 5, Mockito, `assertThrows`, let exceptions propagate.

## Other libraries you'll meet
| Library | Used for |
|---|---|
| Resilience4j | `@Retry` + fallbacks on command handlers |
| Spring Batch + Quartz | jobs and Close of Business |
| Liquibase | schema migrations |
| Avro | event serialisation |
| MapStruct | DTO ↔ entity mapping (`mapper` packages) |
| Feign | generated HTTP client used by integration tests |
| Testcontainers | real databases in tests |

## Check yourself
- [ ] Why does `@Transactional` on a private method or a self-call do nothing?
- [ ] What's the difference between `REQUIRED` and `REQUIRES_NEW`, and why would an error-audit write use the latter?
- [ ] You modify `loan.setFoo(x)` inside a transactional service and never call `save`. Is it persisted? Why?
- [ ] Why would a read endpoint use `JdbcTemplate` instead of loading `Loan` entities?
