# ADR-003: Automated testing and release strategy

Status: accepted for planning.

Use GitHub Actions for repeatable formatting, analysis, unit/BLoC/widget tests, integration tests, coverage validation, secret scanning and platform builds. Pin Flutter with FVM. CI validates changes; internal QA distribution uses Firebase App Distribution when configured; production deployment requires separate explicit owner approval. Alternatives: manual testing or another CI provider. Automation reduces regressions but requires runner maintenance, emulator/device setup and protected signing credentials. Every release requires successful mandatory checks, QA evidence for the exact candidate and owner approval. Before CI exists use documented applicable manual verification. See [testing strategy](../../TESTING.md).
