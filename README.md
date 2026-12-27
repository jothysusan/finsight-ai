# FinSight AI

Flutter personal finance management for Android and iOS: record income and expenses, understand spending, manage budgets, and receive consent-based AI insights.

## Status
Planning v0.1.0; Task 1 documentation revision awaiting PR review. No runnable app or release exists.

## Configuration
- Dart project: finsight_ai; application identifier: com.finsight.app.
- English, INR, single currency initially; system theme by default.
- Public repository, no license selected. Public visibility does not grant reuse permission.
- Development, QA and production environments.

## Planned stack
Flutter/Dart pinned with FVM; feature-first Clean Architecture, BLoC/Cubit, Equatable, manual GetIt, GoRouter, Material 3, shared_preferences for theme preferences. Firebase Auth/Firestore, Hive CE, Dio when needed, fl_chart and authenticated server-side AI are introduced when required.

## Scope
Manual financial records, dashboards, budgets, offline sync, AI insights, opt-in notifications and account management. No bank connections, automated transfers, payment processing, investment or cryptocurrency trading, automatic currency conversion or shared family accounts in v1.0.

## Documentation
- [Roadmap](ROADMAP.md)
- [Progress](PROGRESS.md)
- [Architecture](ARCHITECTURE.md)
- [Testing](TESTING.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)
- [Functional requirements](docs/requirements/functional_requirements.md)
- [Non-functional requirements](docs/requirements/non_functional_requirements.md)
- [ADR-001](docs/adr/0001-clean-architecture.md), [ADR-002](docs/adr/0002-state-management.md), [ADR-003](docs/adr/0003-testing-and-release-strategy.md)
- [Decision log](docs/decisions/decision_log.md)
- [Traceability matrix](docs/requirements/traceability_matrix.md)
- [Security guidelines](docs/security/security_guidelines.md)
- [Foundation release plan](docs/releases/v0.1.0.md)

## Getting started
Setup instructions follow approved Flutter initialization. No build commands are available yet. Never commit secrets or real financial records.
