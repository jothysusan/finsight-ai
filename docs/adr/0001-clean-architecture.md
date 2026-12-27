# ADR-001: Feature-first Clean Architecture

Status: accepted for planning.

Context: the app will grow from a shell to authentication, transactions, sync and AI. Decision: organize by feature with presentation, domain and data boundaries; domain remains independent of SDKs. Alternatives: layer-first MVVM or a single feature/service layer. Benefits: isolated tests, replaceable data sources and clear ownership. Costs: more files and mapping; avoid unnecessary abstractions. Verify dependency direction during review and testing.
