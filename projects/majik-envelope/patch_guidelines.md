# Patch guidelines

## Size and scope of a fix
Fix the protocol or parser root cause at the narrowest shared boundary. Avoid unrelated refactors. Preserve MJKMSG V1 and legacy V3 compatibility; any wire-format or cryptographic transcript change must be explicitly versioned and documented.

## Code style
Follow strict TypeScript conventions, immutable suite/handler registries, typed protocol structures, and existing error semantics. Keep domain separation and transcript ordering explicit. Do not silently fall back between protocol versions or suites.

## Tests
Add Vitest regression tests for malformed CBOR/Base64, duplicate recipients, unknown suites, wrong key lengths, encapsulation failures, tampered wrappers/content, trailing bytes, size and compression limits, and both shared/per-recipient distribution. Use deterministic test keys and fixtures only; never production secrets. Cryptographic transcript changes require updated normative vectors.

## Branch and commit message
Target the repository's default branch. Use a concise component-first imperative subject, for example: mjkmsg: reject invalid recipient wrapping metadata.
