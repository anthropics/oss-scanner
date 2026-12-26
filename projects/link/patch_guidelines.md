# How we would like patches made

## Size and scope of a fix

As narrow as possible: fix the reported bug at its root in the existing code path, without unrelated refactors or renames. If the same mistake appears in several sibling handlers, fix the shared helper rather than only one call site.

## Code style

- Go: standard `gofmt`/`go vet` clean; follow the existing Chinese doc comments where the surrounding file uses them; keep the existing error/response conventions in `internal/handler/`.
- Dart: keep `flutter analyze --no-fatal-infos` clean; match surrounding naming and structure.
- Rust: keep `cargo test` green; do not touch generated files (`frb_generated.rs`).

## Tests

- Go: add a regression test in the nearest `*_test.go` in the same package (handler tests use SQLite fixtures and `httptest`).
- Flutter: add a test under `frontend/test/` named `*_test.dart`.
- Rust: add a `#[test]` in `frontend/rust/link_core/src/api.rs`.

## Branch and commit message

Patch `main`. Subject line in the form `component: what changed` (e.g. `handler: require conversation membership before reading messages`), one commit per fix.
