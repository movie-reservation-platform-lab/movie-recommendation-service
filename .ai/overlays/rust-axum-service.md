# movie-recommendation-service: rust-axum-service overlay

## Provenance

- The implementation baseline is `axum_tools_random_api` branch
  `demo-multi-service-observability` at commit `3ea72f3`, which is present in
  this repository's Git history.
- Preserve its proven runtime and observability behaviour while improving unsafe
  runtime error handling and extracting recommendation-specific modules where
  that makes behaviour clearer.
- Do not reintroduce the historical co-located Python MCP package; that code is
  owned by `movie-recommendation-mcp`.

## Service rules

- Keep recommendation decisions in deterministic modules that do not depend on Axum.
- Do not accept request-controlled faults or caller-selected catalog snapshots.
  Random snapshot sampling stays in the catalog adapter; domain ranking stays pure.
- Metric attributes stay low-cardinality: route, outcome, status class, and the
  fixed compatibility fault value. Keep request, trace, user, and movie IDs out
  of metric labels.
- Record enough duration and outcome evidence to explain slow and failed demo paths.
- Tests cover normal, invalid, and catalog or ranking failure behaviour.

## Commands

- Format: `cargo fmt --all -- --check`
- Lint: `cargo clippy --all-targets -- -D warnings` and
  `cargo clippy --all-targets --all-features -- -D warnings`
- Tests: `cargo test --all-targets`
