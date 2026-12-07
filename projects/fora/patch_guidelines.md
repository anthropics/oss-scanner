# Patch Guidelines

## Size and scope of a fix
- Keep patches minimal and focused on the root cause; avoid unrelated refactoring or formatting churn.
- When a bug belongs to a shared validation or CRDT helper (for example CBOR deserialization, signature verification, or deterministic cap enforcement), fix it in the shared helper rather than patching only one call site.
- Never modify pre-built `.wasm` binaries under `ui/public/contracts/` or hand-edit delegate key registries.

## Code style
- Follow standard Rust idioms and `cargo fmt` formatting.
- Ensure patches compile with zero warnings under `cargo clippy --workspace --all-targets -- -D warnings` (and `cargo check -p fora-ui --target wasm32-unknown-unknown` for UI changes).
- Keep comments brief and focused on security invariants that are not obvious from the code.

## Tests
- Include a focused unit regression test in the affected crate (`common/`, `topic-core/`, `dm-core/`, `directory-core/`, `vault-core/`, `fora-blob-core/`, `ui/`, or the isolated contract/delegate crate) that fails before the patch and passes after it.

## Branch and commit message
- Target the `trunk` branch.
- Use a concise subject line in the form `<component>: <what changed>`.
