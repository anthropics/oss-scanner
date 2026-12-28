# Patch guidelines

## Size and scope of a fix
Fix the protocol or filesystem root cause at the narrowest shared boundary. Avoid unrelated refactoring. Preserve MJKB V1-V4 compatibility and TypeScript/Rust wire behavior; protocol changes must be explicitly versioned and documented.

## Code style
Run rustfmt and Clippy with warnings denied. Prefer safe Rust, existing error types, and zeroizing secret wrappers. Do not publish provisional plaintext or weaken resource bounds. Keep unsafe code out of protocol and cryptographic logic.

## Tests
Add regression coverage for parser bounds, invalid CBOR, wrong versions, recipient mismatch, tampered wrappers/records/manifests, truncation, trailing data, compression limits, cancellation, staging rollback, and path containment as relevant. Changes to cryptographic transcripts or binary formats require deterministic conformance fixtures and TypeScript/Rust interoperability coverage. Preserve fuzz regressions and minimize any crashing corpus input.

## Branch and commit message
Target master. Use a concise component-first imperative subject, for example: mjkb-v4: reject trailing bytes after the final manifest.
