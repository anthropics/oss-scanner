# Patch guidelines

## Size and scope of a fix
Fix the protocol or validation root cause at the narrowest shared boundary. Avoid unrelated refactors. Preserve V1 compatibility and V2 wire semantics; any protocol change must be explicitly versioned and documented.

## Code style
Follow the strict TypeScript project conventions, typed protocol models, immutable registries, and existing error semantics. Do not add silent algorithm fallback, permissive parsing, or broad exception swallowing.

## Tests
Add regression cases to the nearest Vitest suite. Include negative tests for malformed inputs, wrong versions, duplicate/mismatched signer data, unknown algorithms, bounds, and trust-policy failures. Changes to canonical payloads, encodings, algorithms, or version dispatch require deterministic fixtures and cross-implementation compatibility coverage.

## Branch and commit message
Target the repository's default branch. Use a concise component-first imperative subject, for example: verification: reject mismatched signer algorithm identifiers.
