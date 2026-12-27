# Architecture

Feature-first Clean Architecture: presentation (widgets, BLoC/Cubit) depends on domain (entities, repository contracts, use cases where useful); data (DTOs, data sources, repository implementations) implements domain contracts. Domain must not import Flutter, Firebase or storage SDKs. Manual GetIt at the composition root wires constructor dependencies. GoRouter owns navigation; Equatable supports immutable state equality. Keep business rules outside widgets and BLoCs.

```mermaid
flowchart TD
  P[Presentation] --> D[Domain]
  A[Data] --> D
  A --> S[External SDKs and storage]
  C[Composition root] --> P
  C --> A
```

## Proposed foundation layout
```text
lib/
  main.dart
  bootstrap.dart
  app/
    app.dart
    di/
    router/
    theme/
  core/
    config/
    constants/
    errors/
    utils/
    widgets/
  features/
    home/presentation/
    settings/presentation/
test/
  app/
  core/
  features/
  helpers/
  goldens/
integration_test/
.github/workflows/
```
Create directories only when needed. Add domain/data layers to features with actual business logic or persistence. Avoid generic base repositories/BLoCs and service locator calls throughout widgets.

## Foundation conventions
Use typed Result and Failure contracts for expected failures; map external exceptions at data boundaries, preserve diagnostic context without sensitive data, and handle unexpected failures safely. Keep immutable states and choose event concurrency per feature. Use centralized Material 3 design tokens and system theme by default; persist preference using shared_preferences. Keep development, QA and production configuration isolated; validate configuration at startup and never treat bundled configuration as secret. Mirror feature structure in tests and inject fake dependencies.

## Financial data and future integration
Use integer minor units plus currency code; INR only initially. Never aggregate different currencies without explicit conversion. Use stable transaction IDs, UTC timestamps and explicit local display conversion. Approve rounding and date boundaries before transactions. Local-first sync requires pending operations, idempotent writes, deletion tombstones and an explicit conflict policy before sync implementation. Isolate data by authenticated UID and enforce server authorization. AI calls use authenticated backend, informed consent and minimal data; never embed provider secrets. AI output is advisory, not authoritative financial calculation.

Pin SDK and dependencies during relevant implementation tasks. See [ADR-001](docs/adr/0001-clean-architecture.md), [ADR-002](docs/adr/0002-state-management.md), [ADR-003](docs/adr/0003-testing-and-release-strategy.md).
