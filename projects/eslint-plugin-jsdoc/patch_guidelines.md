# How we would like patches made

## Size and scope of a fix
- As narrow as possible, no refactoring. If the same mistake is in several places, fix all of them.
- Do not change what a rule reports for ordinary comments.

## Code style
- Plain JavaScript with types in JSDoc. Few comments, only where the code is not obvious.

## Tests
- Add a case to `test/rules/assertions/<ruleName>.js`; each error of an `invalid` case needs its `line`. The project requires 100% coverage.
- Do not edit `docs/`, `README.md` or `src/rules.d.ts`. They are generated.

## Branch and commit message
- Against `main`, with a subject like "fix(`check-types`): what a user notices".
