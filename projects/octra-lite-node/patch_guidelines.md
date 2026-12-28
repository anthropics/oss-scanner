# Patch guidelines for Octra Lite Node

## Size and scope of a fix
- Keep fixes narrow and surgical at the root cause. When the same missing validation or bound check appears across sibling handlers or shared helpers, fix the shared helper rather than patching only one call site.
- Avoid unrelated refactoring, formatting churn, or new external opam/Cargo dependencies.

## Code style
- Match the existing OCaml (4.14.2), C++17, C, or Rust (1.88.0) conventions of the touched module.
- Preserve existing `SPDX-License-Identifier: BSD-3-Clause` headers and `.mli` signatures unless an interface change is strictly required.
- Keep warning-free builds under the strict flags in `bin/dune` (`-warn-error -a+31`).
- Keep comments concise and limit them to non-obvious protocol invariants or consensus/cryptographic safety bounds.

## Tests
- Add a focused regression test in `/src/test/` (or `lib/core/circle_wasm_native/src/` for Rust/wasmi fixes) that fails before the patch and passes after it, runnable offline via `python3 controls/lib/gc_build.py -- dune ...` or `cargo test --offline --locked`.

## Branch and commit message
- Target the `mainnet` branch.
- Use a short imperative subject line with a subsystem prefix (for example, `pvac: reject malformed zero-proof edge index` or `rpc: cap receipt decode size before parsing`).
