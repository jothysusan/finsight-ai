# Release roadmap

| Version | Scope and exit outcome |
|---|---|
| v0.1.0 | Foundation, navigation, themes, environment configuration, tests and CI; runnable verified shell |
| v0.2.0 | Authentication, sessions, protected routes and applicable account deletion; secure account lifecycle |
| v0.3.0 | Income, expenses, categories, CRUD and filters; validated and authorized records |
| v0.4.0 | Balance, summaries and charts; verified financial totals |
| v0.5.0 | Hive CE, offline CRUD, retries, sync status and conflicts; reliable local-first behavior |
| v0.6.0 | Budgets and analytics; verified limits and trends |
| v0.7.0 | Authenticated AI backend, consent, data minimization, rate limits and graceful failures |
| v0.8.0 | Opt-in notifications and personalization |
| v0.9.0 | Remaining account/data management, security hardening, accessibility, profiling and store readiness |
| v1.0.0 | Final regression, QA, release documentation and approved production distribution |

Each release builds on prior releases and requires approved acceptance criteria, relevant unit/BLoC/widget/integration and regression tests, CI build, QA verification, release notes and owner approval. Security, privacy and accessibility apply from the foundation onward; account deletion must accompany account creation where required. Stable IDs and repository/local data boundaries must anticipate sync from v0.3. Full offline CRUD is delivered in v0.5; earlier connectivity behavior must be specified before transaction implementation. Refine each release's detailed acceptance criteria before coding. See [foundation plan](docs/releases/v0.1.0.md).
