# How we would like patches made

## Size and scope of a fix

- Fix the root cause cleanly in the shared helper or validation boundary (not only one call site if siblings share the same helper), while avoiding unrelated refactoring.
- Keep patches small and focused on the vulnerability and its regression test.

## Code style

- Do not add code comments (`//`, `/* */`, `#`, doc comments) anywhere in source, script, or config files; the repository's `apps/browser/src/conventions.test.mjs` check rejects comments in code. Use clear function and variable names instead.
- Follow standard `cargo fmt` formatting for Rust and existing file conventions for TypeScript/JavaScript/C++.
- Keep OS-specific `#[cfg(target_os = ...)]` code confined to platform adapter modules rather than shared state or UI code.

## Tests

- Add a focused regression test in the nearest existing test module or `tests/` file that fails before the fix and passes after it.
- If the fix adds or updates a trust boundary guard, update the corresponding row in `apps/browser/src/boundaries.json`.

## Branch and commit message

- Base patches against `main`.
- Put the why and root cause in the commit message subject/body (e.g., `component: concise description of the fix`).
