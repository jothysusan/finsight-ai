# Functional requirements

| ID | Requirement | Release |
|---|---|---|
| FR-001 | App shell and navigation | v0.1 |
| FR-002 | Light, dark and system themes | v0.1 |
| FR-003 | Sign in, sign out and authentication state | v0.2 |
| FR-004 | Create, edit, delete and list income/expenses | v0.3 |
| FR-005 | Categories and transaction filters | v0.3 |
| FR-006 | Balance, spending summaries and charts | v0.4 |
| FR-007 | Offline CRUD, sync status and conflict handling | v0.5 |
| FR-008 | Budget limits and progress | v0.6 |
| FR-009 | Spending trends and analytics | v0.6 |
| FR-010 | Consent-based AI insights with graceful failures | v0.7 |
| FR-011 | Opt-in notifications and preferences | v0.8 |
| FR-012 | Account deletion and data management | v0.2–v0.9 |

FR-001 and FR-002 are mandatory for foundation. Each later release requires approved detailed scenarios before implementation. Cover success, empty, loading and error states where applicable; validate inputs and authorization. Implement account deletion alongside account creation where required. No bank connections or automated financial transactions in initial scope.

## FR-001 — App shell
As a user I want to navigate between main sections to access available features.

- AC-001.1: App launches successfully.
- AC-001.2: Home displayed by default.
- AC-001.3: Main navigation destinations accessible.
- AC-001.4: Selected destination highlighted.
- AC-001.5: Back navigation behaves correctly.
- AC-001.6: Invalid routes show controlled error screen.
- AC-001.7: Unimplemented features show clear placeholders.
- AC-001.8: Navigation widget and integration tests pass.

## FR-002 — Theme
As a user I want light, dark or system appearance.

- AC-002.1: Light theme supported.
- AC-002.2: Dark theme supported.
- AC-002.3: System theme default.
- AC-002.4: Theme changes apply throughout app.
- AC-002.5: Selection persists after restart.
- AC-002.6: Text readable in both themes.
- AC-002.7: Theme Cubit transitions tested.
- AC-002.8: Theme switching widget and integration tests pass.

See [traceability matrix](traceability_matrix.md).
