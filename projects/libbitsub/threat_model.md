# Threat model

## What this project does and where untrusted input enters
- libbitsub parses and renders graphical subtitles (PGS `.sup`, VobSub `.idx`/`.sub`, DVB-SUB, and VobSub tracks inside Matroska `.mks`) in the browser through WebAssembly, with a TypeScript wrapper.
- All subtitle bytes are untrusted. They usually come from a remote server (often through HTTP Range requests) or from a file the user opens, and an application may load files chosen by third parties.
- The TypeScript wrapper also takes options from the embedding application (layout, rendering backend, worker and WASM asset URLs). Those are trusted: they come from the site's own code, not from the subtitle file.

## Components that matter most / least
- Most important: the Rust parsers and decoders in `crates/core/src/` (`pgs/`, `vobsub/` including `mks_parser.rs` and `idx_parser.rs`, `dvb/`, and the RLE decoders), and the WASM bindings in `src/lib.rs`.
- Also in scope: the TypeScript wrapper in `src/ts/` (range/streaming loader, worker messaging, frame export, WebGPU/WebGL2/Canvas2D renderers).
- Out of scope: `demo/` (the demo site), `docs/`, `examples/`, `references/`, and the build scripts in `scripts/`.

## How to exercise it
- `cargo test --workspace` runs the Rust tests. `bun test src/ts` runs the TypeScript tests.
- Sample inputs are in `crates/core/src/testfiles/` and `src/testfiles/` (VobSub `.idx`, `.sub` and `.mks`).
- `libbitsub-core` is a plain Rust crate, so its parsers can be driven natively (for example from a small test or fuzz harness) without a browser.

## How you rate severity
- The code runs in a browser's WebAssembly sandbox, so memory corruption cannot escape it directly. Memory-safety bugs in `unsafe` code, or out-of-bounds writes reachable from a crafted subtitle file, are high.
- A crafted file that leaks data from the page or another origin, or that runs script in the embedding page, is critical.
- A crafted file that panics, aborts the WASM module, hangs, or allocates without bound (denial of service of the player tab) is medium.
- Rendering glitches with no security impact are low or not a vulnerability.

## Anything to leave alone
- Do not report the use of `panic = "abort"` in release builds by itself; report the input that triggers the panic.
