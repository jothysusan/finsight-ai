# ADR-002: BLoC and Cubit

Status: accepted for planning.

Use Cubit for straightforward state transitions and BLoC for event-driven flows where explicit events and concurrency handling are valuable. Alternatives: Provider and Riverpod. BLoC offers explicit transitions and bloc_test support, at the cost of boilerplate. Keep business rules in domain, inject dependencies and avoid storing BuildContext in BLoCs. Test loading, success, empty and failure states; choose event concurrency behavior per feature.
