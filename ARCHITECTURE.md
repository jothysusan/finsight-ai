# Architecture

Use feature-first Clean Architecture: presentation (widgets, BLoC/Cubit), domain (entities, repository contracts, use cases where useful), data (DTOs, data sources, repository implementations). Domain must not import Flutter, Firebase or storage SDKs. Presentation depends on domain; data implements domain contracts. GetIt wires dependencies at the composition root; inject dependencies through constructors. GoRouter owns navigation. Core contains genuinely shared errors, configuration and design tokens.

Use integer minor units plus currency code for money; avoid floating point arithmetic for balances. Use stable transaction IDs and UTC timestamps with explicit local display conversion. Local-first synchronization will require pending operations, idempotent writes, deletion tombstones and an explicit conflict policy; finalize these before implementing sync. Isolate user data by authenticated UID and enforce authorization server-side. AI calls go through an authenticated backend; never embed provider secrets. Send only necessary data with informed consent. AI output is advisory, not authoritative financial calculation.

SDK and dependency versions will be pinned and verified in the foundation phase. See [ADRs](docs/adr/).
