# Patch guidelines

## Size and scope of a fix
Fix the protocol or validation root cause at the narrowest correct boundary. Avoid unrelated refactors. Preserve V1 compatibility and V2 wire behavior; protocol changes must be explicitly versioned and documented.

## Code style
Run rustfmt and Clippy with warnings denied. Follow existing Rust ownership and error conventions. Avoid unsafe code and unnecessary secret copies. Use existing zeroizing types and explicit error handling.

## Tests
Add deterministic regression tests to the nearest Rust test module. Cover malformed records, wrong versions, invalid signatures, mismatched keys, algorithm purpose errors, bounds, path handling, and trust-policy failures. Changes to canonical payloads, wire encoding, algorithms, or version dispatch require shared TypeScript/Rust vectors and interoperability tests. Exercise CLI filesystem protections on supported platforms.

## Branch and commit message
Target master. Use a concise component-first imperative subject, for example: verification: reject mismatched signer algorithm identifiers.
