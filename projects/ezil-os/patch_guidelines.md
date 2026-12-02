# How we would like patches made

## Size and scope of a fix
- Keep the fix narrow. Fix the faulty check at the trust boundary where the input is first parsed or authorised
  (the route handler, request parser or validator), and do not refactor around it.
- Fail closed. Refuse the request with a fixed error code, following the existing error lists in that file (for
  example the `*_ERRORS` constants in `worker/src/`), rather than throwing a generic error or returning partial data.
- If one shared helper is at fault, fix the helper once instead of patching every caller.
- Do not edit these by hand:
  - generated files (`*.generated.ts`);
  - the committed shell bundle (`app/public/os/bundle.min.js`; it is rebuilt by `shell/build-shell.sh`);
  - lockfiles;
  - database migrations that already exist. Add a new migration instead.

## Code style
- TypeScript, in the style of the surrounding file: 4-space indent, and 2 spaces in JSON, YAML and Markdown (see
  `.editorconfig`).
- Few comments. Add a comment only where the reason for a check is not obvious, and say why, not what.
- No new dependencies.

## Tests
- Add a regression test next to the changed file, in that directory's existing `*.test.ts` style. It must fail before
  the fix and pass after it.
- Tests run with `bun test` in `worker/`, `sdk/`, `mcp/`, `local/`, `native/` and `tools/`, and with `bun run test`
  (vitest) in `app/`.
- Tests must not need a network, a database, a cloud account or a Docker socket.

## Branch and commit message
- Write the patch against `main`.
- Write the subject line in plain English, describing the effect for users, for example "Refuse a preview token
  minted for another computer".
- Do not add a `Signed-off-by` line. The maintainer who applies the patch adds the DCO sign-off.
