# How we would like patches made

## Size and scope of a fix

- Keep the fix narrow and focused on the root cause without unrelated refactoring.
- Preserve public APIs and backward compatibility with existing DPAPI v10 / legacy Electron credential formats where applicable.
- When fixing a policy or containment bypass, apply the check at the shared helper boundary rather than only one call site.

## Code style

- Rust 2024 edition, UTF-8 without BOM, LF (`\n`) line endings.
- Format with `cargo fmt --all` and ensure `cargo clippy --workspace --all-targets --locked -- -D warnings` passes.
- Keep comments minimal: explain invariants or `SAFETY:` requirements on `unsafe` blocks, not obvious code.

## Tests

- Add a focused regression test to the matching integration test file under `crates/lampas-launcher-core/tests/` (`policy_config_tests.rs`, `auth_services_tests.rs`, `sync_storage_tests.rs`, `config_patch_parity.rs`, `mc_runtime_tests.rs`, `diagnostics_tests.rs`) or unit tests under `crates/lampas-launcher-gpui/src/`.
- Tests must run offline with `cargo test --workspace --locked`, using loopback sockets or `tempfile::TempDir` rather than external services.
- Confirm the regression test fails before the fix and passes after it.

## Branch and commit message

- Target `main`.
- Use a Conventional Commits subject line, for example `fix(core): reject symlinked destination during config patch`.
