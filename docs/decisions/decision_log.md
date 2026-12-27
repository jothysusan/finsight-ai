# Decision log

Owner approved Task 1 revision scope; final PR acceptance pending.

| ID | Approved decision |
|---|---|
| DEC-001 | English |
| DEC-002 | INR |
| DEC-003 | Single currency initially |
| DEC-004 | No license for now |
| DEC-005 | GitHub Flow |
| DEC-006 | Squash merge |
| DEC-007 | Manual GetIt |
| DEC-008 | Equatable |
| DEC-009 | Typed Result and Failure |
| DEC-010 | shared_preferences for theme |
| DEC-011 | System default theme |
| DEC-012 | 80% overall line coverage; 90% domain/BLoC, 100% critical calculations when applicable |
| DEC-013 | Development, QA, production |
| DEC-014 | GitHub secret protections where available and Gitleaks |
| DEC-015 | Selected stable golden tests |

Rationale: keep the initial scope achievable, explicit state and dependency boundaries testable, preferences lightweight, releases reproducible and environments isolated. See [architecture](../../ARCHITECTURE.md) and [testing](../../TESTING.md).

## Deferred decisions
- Task 3: exact compatible stable Flutter/FVM, bundled Dart, Android/iOS minimums (API 24/iOS 15 candidates only), JDK, AGP, Xcode, dependencies and reference devices.
- v0.2: authentication methods and account lifecycle.
- v0.3: Firestore schema/indexes, categories, connectivity, rounding/date rules.
- v0.4: charts.
- v0.5 or earlier if needed: Hive schema/encryption; conflict policy before sync.
- v0.6: budget calculations.
- v0.7: Gemini/OpenAI, Functions/Run, AI retention and cost limits.
- v0.8: notifications.
- Before distribution: signing and distribution details; before production: monitoring.
