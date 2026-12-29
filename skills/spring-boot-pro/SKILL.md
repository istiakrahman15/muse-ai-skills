---
name: spring-boot-pro
description: Professional Spring Boot development: auto-configuration, dependency injection, Spring Data JPA, Spring Security, Actuator, configuration profiles, and production deployment. Use when writing, reviewing, or debugging Spring Boot applications.
category: backend-and-apis
---

# Spring Boot Pro

## Overview

Spring Boot is not "Spring without XML". It is an opinionated runtime:
starters pull a curated dependency graph, auto-configuration wires beans
from what is on the classpath and what properties say, and Actuator,
externalised configuration, and embedded servers make the result
operable. Professional Boot work means knowing which of those opinions
you are accepting, where the seams are when you need to override them,
and never fighting the framework with manual bean wiring it already
does better.

## When to use

- Building or reviewing a Spring Boot REST API, worker, or monolith.
- Debugging startup failures, bean conflicts, or auto-configuration
  that did not trigger (or triggered when it should not have).
- Designing persistence with Spring Data JPA, security with Spring
  Security, or configuration across environments.
- Preparing a Boot app for production: health checks, metrics,
  graceful shutdown, container or JVM tuning.

## Core concepts

- Starters and auto-configuration: a starter is just a POM; the real
  behaviour comes from `@AutoConfiguration` classes gated by
  `@ConditionalOnClass`, `@ConditionalOnMissingBean`, and properties.
  When something is missing, run with `--debug` and read the condition
  evaluation report before adding beans by hand. Defining your own bean
  of a type usually backs off the auto-configured one; that is the
  intended override seam.
- Dependency injection: constructor injection only, with `final`
  fields. Field injection hides dependencies, breaks immutability, and
  makes unit tests need reflection. One constructor needs no
  `@Autowired`. Circular dependencies are a design smell; Boot refuses
  them by default for a reason, so split the responsibilities instead
  of reaching for `@Lazy`.
- Configuration: bind related settings to a `@ConfigurationProperties`
  record with validation (`@Validated`, `@NotBlank`, `@Positive`)
  instead of scattering `@Value`. Profiles (`dev`, `prod`) select
  property files, but secrets come from the environment or a secret
  manager, never from a committed `application-prod.yml`. Relaxed
  binding means `MY_APP_TIMEOUT` maps to `my-app.timeout`; know it
  before debugging why an env var "does nothing".
- Web layer: controllers stay thin: validate input with Bean
  Validation (`@Valid` on `@RequestBody`), delegate to a service, and
  return DTO records, never JPA entities. Serialising entities leaks
  lazy-loading proxies, internal fields, and bidirectional cycles.
  Errors go through one `@RestControllerAdvice` returning RFC 9457
  `ProblemDetail` bodies so clients get one error shape.
- Transactions: `@Transactional` belongs on service methods, and it
  works through a proxy. Calling a transactional method from another
  method in the same class bypasses the proxy and silently runs
  without a transaction. Default rollback is on unchecked exceptions
  only; checked exceptions commit unless `rollbackFor` says otherwise.
  Keep transactions short: no remote HTTP calls inside them.
- Spring Data JPA: derived queries and `@Query` cover most cases;
  `Pageable` for every list endpoint, no unbounded `findAll()` in a
  request path. The N+1 problem shows up as one query per row for a
  lazy association: fix with `JOIN FETCH`, `@EntityGraph`, or DTO
  projections, and prove it with SQL logging in tests, not by hope.
  `open-in-view` defaults to true and hides these costs until
  production; turn it off and fetch deliberately in the service layer.
- Spring Security: configure a `SecurityFilterChain` bean; the old
  `WebSecurityConfigurerAdapter` is gone. Stateless APIs disable CSRF
  and sessions explicitly and validate JWTs as an OAuth2 resource
  server rather than hand-rolling token parsing. Authorisation rules
  are ordered, first match wins, so put specific paths before
  `anyRequest()`. Method security (`@PreAuthorize`) complements, not
  replaces, URL rules. Passwords are hashed with BCrypt via
  `PasswordEncoder`; never store or log a raw password.
- Actuator and observability: expose only `health`, `info`, and
  `metrics` publicly; everything else stays authenticated or off.
  Separate liveness and readiness probes (`/actuator/health/liveness`,
  `/readiness`) so Kubernetes restarts a dead process but only routes
  traffic to a ready one. Micrometer timers and counters around
  business operations beat log-scraping for alerts.

## Workflow

1. Start from Spring Initializr with the starters you actually need;
   every starter is attack surface and startup time.
2. Model the domain and API contract first: DTOs, validation rules,
   error shape, pagination. Then entities and repositories.
3. Write configuration as a typed, validated properties record and
   fail fast at startup when it is wrong.
4. Implement service-layer logic with transactions at that boundary;
   keep controllers free of business rules.
5. Add security early, with tests for 401, 403, and the happy path,
   not as a final-week surprise.
6. Enable Actuator health groups and graceful shutdown
   (`server.shutdown=graceful`), then verify behaviour under a real
   SIGTERM, not just `Ctrl+C`.
7. Build a layered container image (Spring Boot buildpacks or a
   multi-stage Dockerfile with `jarmode=layertools`), run as a
   non-root user, and set JVM heap via container-aware defaults
   instead of a fixed `-Xmx` copied from a blog.

## Pitfalls

- Adding `@ComponentScan` packages or `@Enable...` annotations Boot
  already handles, then debugging duplicate beans.
- `@Transactional` on private methods or self-invoked methods, where
  the proxy never sees the call.
- Returning entities from controllers and meeting
  `LazyInitializationException` or infinite JSON recursion in prod.
- `ddl-auto=update` outside local development. Schema changes belong
  in Flyway or Liquibase migrations, reviewed like code, with
  `ddl-auto=validate` in production.
- Catching exceptions inside a transactional method and swallowing
  them, which commits partial work and marks the transaction
  rollback-only in confusing ways.
- Exposing all Actuator endpoints, including `env` and `heapdump`,
  on the public port.
- Blocking calls (JDBC, `RestTemplate` without timeouts) on a WebFlux
  event loop, or the reverse: adopting WebFlux when the team and the
  database driver are blocking. Pick one model per service.
- No timeouts on outbound clients. Boot will happily wait forever;
  set connect and read timeouts on every `RestClient`, `WebClient`,
  and datasource pool (`maximum-pool-size` sized to the database,
  not to the thread count).

## Testing and quality

- Slice tests over full context where possible: `@WebMvcTest` for
  controllers, `@DataJpaTest` for repositories, plain unit tests with
  Mockito for services. Reserve `@SpringBootTest` for a few true
  integration paths; a suite that boots the whole context per class
  gets slow and then gets skipped.
- Use Testcontainers for PostgreSQL, MySQL, or Kafka instead of H2.
  H2 accepts SQL and behaviour your real database rejects, so green
  tests prove less than they look.
- Test migrations against an empty database and against the previous
  release's schema; both directions happen in real deploys.
- Assert the error contract (`ProblemDetail` fields, status codes)
  and security rules in tests, not only success responses.
- Check startup time and image size in CI when adding starters;
  Native Image (GraalVM) is an option for cold-start-sensitive
  services, but verify reflection-heavy libraries work before
  committing to it.
