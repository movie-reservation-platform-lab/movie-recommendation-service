# movie-recommendation-service: rust-testing overlay

## Starting regression suite

Treat the router and fault-path tests from `axum_tools_random_api@3ea72f3` as
the starting regression suite. Preserve current contracts while replacing
retired request-fault tests with deterministic catalog and error cases.

## What to cover here

- Unit tests: recommendation rules, bounds and defaults, rating calibration,
  trace parsing, and response and error mapping.
- Table-driven cases for bounds, defaults, and catalog snapshot outcomes.
- Every catalog snapshot, successful and failed ranking, and metadata
  noninterference.
- Canonical-build success and failure paths; no statistical assertions.
- Missing or malformed propagation headers, including malformed or all-zero
  trace IDs.
- Telemetry disabled or exporter setup failure.
- Graceful shutdown and the health and readiness contracts where changed.
- In-memory production adapters are named for their role (`InMemoryCatalog`);
  `FakeCatalog` is reserved for a test double.
