# Patch guidelines

## Size and scope of a fix
Fix the shared protocol or validation root cause. Avoid unrelated refactors. Preserve MJKB V1-V4 compatibility and cross-language wire behavior; any format change must be versioned and documented.

## Code style
Follow existing strict TypeScript conventions, typed format models, streaming abstractions, and error behavior. Keep cryptographic transcripts explicit. Never weaken bounds or publish provisional plaintext to make a test pass.

## Tests
Add regression coverage to the nearest Vitest suite. Include malformed/truncated/trailing input, record ordering, recipient mismatch, tampered tags/manifests, compression bombs, stream cancellation, staging rollback, and path boundary cases as relevant. Changes to the format or cryptographic transcript require deterministic fixtures and TypeScript/Rust interoperability coverage.

## Branch and commit message
Target the repository's default branch. Use a concise component-first imperative subject, for example: mjkb-v4: reject trailing bytes after the final manifest.
