# How we would like patches made

## Size and scope of a fix

- Fix the cause where it is. No refactoring, no new dependency, and no second way of doing the same thing.

## Code style

- TypeScript, formatted with `pnpm format` and clean under `pnpm lint` and `pnpm typecheck`.
- Comments only where the code can't say it.

## Tests

- Add a test that fails without the fix, beside the nearest existing ones. Keep every other test passing.

## Branch and commit message

- Against `main`. One plain sentence that says what the change does.
