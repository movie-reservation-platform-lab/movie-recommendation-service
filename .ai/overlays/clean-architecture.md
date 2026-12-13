# movie-recommendation-service: clean-architecture overlay

## Responsibility paths

- Recommendation domain: typed movie values, filtering, ranking, bounds, and
  deterministic selection rules, in `src/domain/`. Testable as plain Rust
  functions without Axum, Tokio timers, environment access, or telemetry SDKs.
- Application operations: the recommendation use case in `src/services/movie/`.
  Add a port only where substituting I/O gives a concrete benefit.
- HTTP boundary: routes, extractors, query parsing, DTOs, and error mapping in
  `src/http/`.
- Infrastructure: the catalog adapter, configuration, and telemetry
  (`src/telemetry.rs`).
- Composition root: `src/main.rs` wires dependencies and owns the process
  lifecycle. Extract cohesive responsibilities from it incrementally. These
  paths describe ownership, not a mandatory target tree. Do not impose a new
  crate or a four-layer layout on this small service.

## Service contracts to preserve

- `/health`, `/ready`, `/movies`, and `/recommendations`, including defaults,
  bounds, response shapes, and error behaviour, during any extraction.
- Snapshot sampling stays in the catalog adapter; calculation and ranking stay
  in the domain. Domain failures propagate through the application service and
  map to safe responses at HTTP. No random decisions, sleeps, runtime fault
  switches, or request-header parsing in recommendation rules.
- Request-selected faults are retired. Catalog snapshots are selected
  internally, never by caller metadata.
- MCP contracts, agent orchestration, and deployment ownership stay outside
  this service (`movie-recommendation-mcp` owns the MCP wrapper).
