# How we would like patches made

## Size and scope of a fix
- Keep every patch as narrow as possible: change only the faulty guard, parser, or helper and avoid unrelated refactoring or reformatting.
- Do not add any new npm or third-party dependencies. Use Node.js 24 built-in modules only.
- Preserve compatibility across both Bash and PowerShell command paths where the affected guard handles both.

## Code style
- Match the existing JavaScript style and conventions in the touched file.
- Add brief comments only where non-obvious parsing or boundary logic needs explanation.

## Tests
- Include a regression test written with Node's built-in test runner (`node --test`) in the nearest existing test file for that component.
- Make sure the new test fails before the fix and passes after the fix with zero network access (`docker run --network none`).

## Branch and commit message
- Target the `main` branch.
- Use a short, plain commit subject line in the form `fix(<component>): <what changed>`.
