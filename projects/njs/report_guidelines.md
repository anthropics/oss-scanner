# How we would like reports written

## Layout and length

Markdown, concise (around one page plus minimal reproducer), with these sections
in order:

1. **Summary** — two or three sentences stating the defect in `njs` C code and
   its concrete impact.
2. **Severity** — severity level per `threat_model.md` and a one-sentence
   justification.
3. **Affected engines and components** — state explicitly whether the defect
   affects QuickJS (`js_engine qjs;` / `qjs_*.c`), the built-in `njs` engine
   (`js_engine njs;` / `njs_*.c`), or shared NGINX module code (`nginx/*.c`).
   Include the scanned commit hash.
4. **Configuration and preconditions** — the minimal, realistic `nginx.conf` and
   `js_import` script required, and who supplies the triggering bytes (for
   example, an unauthenticated HTTP/Stream client or a side-call HTTP peer).
5. **Root cause** — exact `file.c:line`, function name, and call/state sequence
   from the network entry point to the faulty operation. Quote the relevant C
   lines directly.
6. **Reproduction** — the smallest self-contained reproducer:
   - Prefer a `Test::Nginx` `.t` script runnable with `prove`, or a minimal
     `nginx.conf` + `.js` + `curl`/Python client command, or a standalone JS
     handler fed untrusted input bytes via `/src/build-asan/njs -n QuickJS`.
   - Include the observed ASan/UBSan report, crash backtrace, or wrong output.
7. **Suggested fix** — see `patch_guidelines.md`.

## Style

- One root cause per report. If both `njs_*.c` and `qjs_*.c` share the same
  design flaw in one module, cover both in a single report and patch.
- Start the report title with the component prefix (`HTTP:`, `Stream:`, `Fetch:`,
  `Shared dict:`, `XML:`, `WebCrypto:`, `Crypto:`, `QuickJS:`, `Modules:`),
  matching the project's commit history.
- Calm, factual technical prose and code blocks; no CVSS vector strings or
  generic disclosure boilerplate.
