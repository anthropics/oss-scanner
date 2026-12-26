# How we would like patches made

## Size and scope of a fix
- Fix the root cause in the shared code, not only the reported call site. If the same mistake exists in sibling code (another import format, another endpoint, the MCP tool that mirrors a REST endpoint), fix it there too or list it.
- No unrelated refactoring and no new dependencies.

## Code style
- Follow the surrounding Kotlin or TypeScript. Format Kotlin with `./gradlew ktlintFormat`, and TypeScript with `npm run eslint -- --fix` in `webapp/`.
- Comment only what the code cannot show.

## Tests
- Add a regression test that fails without the fix, next to the existing tests of that component.

## Branch and commit message
- Against `main`, with a conventional commit subject, for example `fix: reject private addresses in webhook URLs`.
