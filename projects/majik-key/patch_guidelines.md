# Patch guidelines

## Size and scope of a fix

Fix the root cause at the narrowest correct boundary. Prefer a shared validation or cryptographic helper when it prevents the same defect across all callers. Avoid unrelated refactors and preserve documented public APIs and serialized compatibility unless a breaking change is necessary and explicitly versioned.

## Code style

Follow the existing strict TypeScript style, module boundaries, and formatting. Do not add inline suppression or weaken type checks to make a test pass. Keep comments limited to non-obvious security invariants.

## Tests

Add a regression test to the nearest Vitest suite. Cover malformed and boundary inputs, failure atomicity, and both success and failure paths. Changes to derivation, KDF profiles, algorithms, or serialization must preserve or add deterministic known-answer and cross-language compatibility vectors. Never use real mnemonics, credentials, or production key material in tests.

## Branch and commit message

Target the repository's default branch. Use a concise imperative commit subject, for example: vault: reject inconsistent encrypted key metadata.
