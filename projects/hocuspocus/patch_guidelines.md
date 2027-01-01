# How we would like patches made

## Size and scope of a fix

- Small, single-purpose diffs. One patch fixes one clearly named problem.
- Fix the root cause where the faulty logic lives. If several packages share the flaw through code in `packages/common` or `packages/server`, fix it there.
- No unrelated cleanup, refactoring, renaming or formatting changes.
- Do not change public API, hook order, hook payloads or default behaviour unless the fix needs it. If it does, say so clearly in the description, because applications depend on them.
- Do not change the wire protocol in a way that breaks existing providers. If a fix needs a protocol change, describe it and do not attach a patch that breaks compatibility.
- Do not add new dependencies.

## Code style

- TypeScript. Follow the code around the change, including its indentation (tabs in most files).
- The repository lints with Biome: run `pnpm exec biome lint` on the changed files and fix what it reports.
- Prefer simple, readable code. Use early returns and clear, full names.
- Few comments. Add one only when the reason for a decision is not clear from the code, and keep it short. Do not describe the vulnerability or its history in code comments. That belongs in the report.

## Tests

- Add a regression test with ava that fails before the fix and passes after it.
- Put it in the matching folder under `tests/`, such as `tests/server/` or `tests/extension-redis/`, in the existing file for that hook or feature when there is one.
- Use the helpers in `tests/utils/` (`newHocuspocus`, `newHocuspocusProvider`, `retryableAssertion`). Bind test servers to `127.0.0.1`.
- Avoid fixed sleeps where possible, because timing-based tests are flaky. Wait for an event or use `retryableAssertion`.
- Make sure `pnpm test` (with Redis running) and `pnpm build:packages` still pass.

## Changelog

Do not edit `CHANGELOG.md` and do not change package versions. Both are generated at release time.

## Branch and commit message

- Make patches against the `main` branch.
- Subject line in the form `type(scope): description`, where the scope is the short package name, for example `fix(server): reject sync messages before authentication completes`.
- Start the description with an imperative verb. Keep exploit details out of the commit message.
