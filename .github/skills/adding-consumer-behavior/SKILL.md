---
name: adding-consumer-behavior
description: Add or change post-registration behavior using the project's composable Consumer<User> pattern.
---

# Adding post-registration behavior

Use this workflow when a change adds, removes, or selects an action that runs after a user is registered.

1. Identify whether the behavior belongs in the default registration flow or is selected by an API request. Keep the choice in the controller only when the request explicitly selects it.
2. Implement each reusable action as a focused method returning `Consumer<User>` in `service/consumer/UserConsumers`. Follow the existing Spring component and logging conventions.
3. Compose selected actions with `andThen()` at the selection point, preserving the required order. Use the existing default pipeline in `UserServiceImpl` for actions that should always run; do not make that implementation decide client-specific behavior.
4. Pass custom behavior through `UserService.register(request, consumer)`. Keep registration and storage in the service implementation, and execute the provided consumer as the existing contract requires.
5. Add focused tests that verify the action is invoked and, where relevant, that chained actions run in order. Follow `UserServiceImplTest` by capturing effects in a list rather than introducing unnecessary mocks.
6. Run `mvn test` and report any failure clearly.

## Project-specific cautions

- The current audit, email, metrics, and push consumers only write log messages; they are illustrative and are not external integrations.
- Consumers run synchronously, after the user is stored. If a consumer throws, the registration call currently fails even though the in-memory user has already been saved. Do not change this behavior accidentally.
- Do not add a new endpoint or dependency unless the request requires it.
