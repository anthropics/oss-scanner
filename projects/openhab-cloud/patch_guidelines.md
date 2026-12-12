# How we would like patches made

## Size and scope of a fix
- Keep it narrow: fix the faulty code path and nothing else. No refactoring, renames or dependency bumps.
- If the same flaw sits in a shared helper (for example a guard in src/routes/middleware.ts), fix it there once rather than at each call site.

## Code style
- TypeScript, matching the code around it. Keep the types strict; do not add `any` or non-null assertions to get around the compiler.
- Comment only where the code is not obvious, in one short plain sentence.
- Any new file needs the EPL-2.0 license header used across src/ (npm run license:update adds it).

## Tests
- Add a regression test with Mocha, Chai and Sinon under tests/mocha/unit/, next to the tests for the code you changed, with dependencies mocked.
- If the bug crosses the Socket.IO relay or needs MongoDB or Redis, add an integration test under tests/integration/ as well.
- npm run typecheck and npm test must pass.

## Branch
- Against main.
