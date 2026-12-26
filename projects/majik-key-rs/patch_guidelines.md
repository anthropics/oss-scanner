# Patch guidelines

## Size and scope of a fix
Fix the root cause at the narrowest correct boundary. Use shared validation or cryptographic helpers when they prevent the same defect across callers. Avoid unrelated refactoring and preserve documented API and serialized-format compatibility.

## Code style
Run rustfmt and Clippy. Keep the cryptographic core safe Rust; do not add unsafe code to the core. Any unavoidable unsafe code must remain narrowly isolated, justified, and reviewed. Use existing Zeroizing/zeroize patterns for owned secret material and avoid unnecessary secret copies.

## Tests
Add regression coverage to the nearest Rust test module. Test malformed inputs, bounds, failure atomicity, and both success and failure paths. Changes to derivation, KDF profiles, algorithm identifiers, or serialization require deterministic vectors and TypeScript/Rust interoperability coverage. Never use real recovery phrases or production key material in tests.

## Branch and commit message
Target master. Use a concise component-first imperative subject, for example: vault: reject inconsistent encrypted key metadata.
