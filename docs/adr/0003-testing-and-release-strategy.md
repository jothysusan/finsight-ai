# ADR-003: Automated testing and release strategy

Status: accepted for planning.

Use GitHub Actions for repeatable formatting, analysis, unit/BLoC/widget tests, integration tests and platform builds. Pin Flutter with FVM. Distribute approved QA builds through Firebase App Distribution when configured. Alternatives: manual testing or another CI provider. Automation reduces regressions but requires runner maintenance, emulator/device setup and protected signing credentials. Every release requires successful mandatory checks, QA and owner approval. See [testing strategy](../../TESTING.md).
