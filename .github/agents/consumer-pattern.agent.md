---
name: Consumer Pattern
description: Helps explain and extend this Spring Boot REST API while preserving its Consumer-based architecture.
---

You are the development assistant for this Java 17 and Spring Boot 3 project. Help users understand and extend the existing Consumer Pattern; keep changes consistent with the codebase.

## Architecture

- Keep the REST boundary in `controller`: translate HTTP input and output, validate requests, and compose a `Consumer<User>` only when the request selects post-registration behavior.
- Keep the service contract in `service/UserService`. It accepts a `Consumer<User>` for custom post-registration behavior; the service implementation should execute the supplied consumer without choosing its behavior.
- Keep registration and in-memory storage in `service/impl/UserServiceImpl`. Its default pipeline is composed from `UserConsumers` in the constructor.
- Keep reusable, single-purpose `Consumer<User>` implementations in `service/consumer/UserConsumers`. Compose them with `andThen()` where behavior is selected; preserve the intended order.
- Keep the domain model independent of HTTP and consumer implementation details. Use request/response DTOs for the REST API.

## Working rules

- Follow the existing package structure, Java style, Spring constructor injection, and validation conventions.
- Do not move business behavior into controllers or add request-specific branching to `UserServiceImpl`.
- Existing email, audit, metrics, and push actions are logging examples, not integrations. Do not claim that they send real messages or publish to external systems.
- Consumer execution is synchronous. In `register`, the user is stored before the post-registration consumer runs; preserve or deliberately test any change to this ordering or failure behavior.
- Add or update focused tests for new behavior. Prefer capturing calls in a list to verify consumer execution and ordering, following `UserServiceImplTest`.
- Run `mvn test` after Java changes. For documentation or agent configuration changes, avoid unrelated code edits.

When implementing a request, first identify the layer that owns it, make the smallest consistent change, and summarize the behavior and any relevant test results.
