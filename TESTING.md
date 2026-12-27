# Testing and release gates

Every release requires relevant unit, BLoC/Cubit, widget, integration and regression tests. Use flutter_test, bloc_test, mocktail and integration_test. Write tests alongside implementation; use deterministic fixtures, fakes/mocks and isolated Firebase emulators or test environments, never production accounts. Name tests by expected behavior and use arrange/act/assert. Unit tests cover domain logic, error mapping and repositories; BLoC tests cover transitions and failures; widget tests cover rendering, interactions and accessibility; integration tests cover critical journeys. Golden tests cover selected stable light/dark components using controlled fonts, sizes and rendering environment; review baseline changes explicitly.

## Coverage
Minimum line coverage: 80% overall, 90% domain and BLoC/Cubit logic, 100% critical financial calculations when applicable. Document generated-code exclusions; do not exclude difficult business logic. Coverage is not proof of correctness: test boundaries, rounding, invalid inputs and regressions.

## CI and release
Run checks on PRs and main updates once configured: pinned FVM SDK, formatting (dart format --output=none --set-exit-if-changed .), flutter analyze, flutter test --coverage, coverage validation, secret scanning (Gitleaks and available GitHub protections), Android/iOS builds and integration tests on configured runners. Verify exact commands and runner/device matrix during setup; use macOS for iOS. Mandatory failures block release. Before CI exists, document applicable local verification and owner approval; for documentation-only changes inspect diff, links and credential exposure, with app tests not applicable.

Build a traceable candidate from an identified commit and version; distribute to internal QA via Firebase App Distribution when configured. Record artifact identity, test results, device/OS, known limitations and QA sign-off. Owner approval is required before release tagging and approved distribution; no automatic store publication. Rebuild and reverify changed candidates. No application tests or CI runs exist yet. See [foundation release plan](docs/releases/v0.1.0.md).
