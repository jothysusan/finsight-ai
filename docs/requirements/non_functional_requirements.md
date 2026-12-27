# Non-functional requirements

| ID | Requirement and verification |
|---|---|
| NFR-001 | Architecture: no Flutter, Firebase or storage SDK imports in domain; inspect dependency boundaries. |
| NFR-002 | Maintainability: SOLID, reusable components, documented decisions; formatting, analysis and review pass. |
| NFR-003 | Security: authenticated requests, least privilege, server authorization, no committed secrets; no unresolved high/critical findings at release. |
| NFR-004 | Privacy: minimize collection, isolate UID data, consent for AI; no real financial data in tests, logs or repository. |
| NFR-005 | Reliability: recoverable errors, offline persistence and idempotent sync; no duplicates in tested retries. |
| NFR-006 | Performance: cold startup within 3 seconds, local interaction response within 200 ms on agreed reference devices; profile/release builds and repeatable scenarios. Frame budget about 16.7 ms at 60 Hz. Production crash-free sessions target at least 99.5% when sufficient usage exists. |
| NFR-007 | Accessibility: normal text contrast at least 4.5:1, large text 3:1, prefer 48x48 logical pixel touch targets, test text scaling up to 200% where supported, semantic labels, TalkBack/VoiceOver, textual chart summaries, errors not color-only. Verify both themes. |
| NFR-008 | Testability: constructor injection, deterministic tests; minimum line coverage 80% overall, 90% domain and BLoC/Cubit, 100% critical financial calculations when applicable. |
| NFR-009 | Deployment: mandatory checks, QA and owner-approved releases. |
| NFR-010 | Compatibility: Android and iOS; minimum OS and device matrix approved during setup; verify supported platforms. |
| NFR-011 | Documentation: update requirements, ADRs, progress, roadmap and changelog. |
| NFR-012 | Financial accuracy: integer minor units and currency codes, INR only initially; test totals, rounding and boundaries. |
| NFR-013 | Scalability: paginated queries, bounded memory, efficient indexes and backend resource limits; proposed initial page size 50 and synthetic dataset 10,000 transactions for profiling. |

Targets are approved planning criteria, not measured results. Confirm reference hardware, measurement protocol and applicable feature scope before verification; record results and limitations. Future-feature targets apply when those features exist.
