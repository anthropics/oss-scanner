# How we would like patches made

## Size and scope of a fix

- As narrow as possible, against `main`. No refactoring or cleanup alongside the fix.
- If the same mistake exists in other backends of the primitive (portable, x86-64, AArch64, WebAssembly) or in the
  Classic, Rustaceous and Python APIs, fix every copy in the same patch.
- Do not change wire formats, constants, buffer sizes, error behavior, or nonce rules, and do not add algorithms.
- Do not add dependencies. The minimum supported Rust version is the `rust-version` in `Cargo.toml`.
- Keep the crate building with no default features. APIs that allocate stay behind the `alloc` feature.

## Code style

- Follow the "Crypto-Specific Rules" in `AGENTS.md`: no secret-dependent branches or addresses, `subtle` or the existing
  helpers for comparison and selection, and zeroization where the surrounding code has it.
- Avoid new `unsafe`. Where it is needed, put a `// SAFETY:` comment before each block and update the inventory in
  `src/unsafe_code.rs`.
- `src/keccak/keccak3_aarch64.rs` is generated. Change `keccak3_aarch64.py` and run it from the repository root.
- Comment only what the code does not make obvious.
- Format with `cargo +nightly fmt --all`. Keep `cargo clippy -- -D warnings` clean for the features you touch.

## Tests

- Add a regression test that fails without the fix, next to the code, or in `tests/integration_tests.rs` for public API
  behavior.
- Prefer a published test vector or a comparison with libsodium to a test that only round-trips random data.
- For a kernel, compare it with the portable backend on the input that failed.

## Commit message

- Conventional commits, as in the history: `fix: reject non-canonical encodings in ...`.
