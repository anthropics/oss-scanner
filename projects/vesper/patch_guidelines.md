# How we would like patches made

## Size and scope of a fix

Narrow and minimal: fix the reported bug in the existing code path without unrelated refactors, renames, or new dependencies. If several call sites share the same mistake, fix the shared helper.

## Code style

- Rust: `cargo fmt` and `cargo test --locked` clean; follow the existing module style and concise Chinese doc comments used throughout `src/`.
- Python: keep the existing standard-library style in `training/` scripts; avoid new third-party dependencies.

## Tests

- Rust: add a regression test next to the code — `#[cfg(test)] mod tests` in `src/knowledge.rs`, `src/tools.rs`, `src/orchestrate.rs`, or the tests module at the bottom of `src/bin/vesper-api.rs` / `src/bin/vesper-mcp.rs` (mock HTTP API via axum, no network).
- Python: add an `unittest` case under `training/test_inference_worker.py`.

## Branch and commit message

Patch `main`. Subject line in the form `component: what changed` (e.g. `knowledge.rs: reject private addresses on every redirect`), one commit per fix.
