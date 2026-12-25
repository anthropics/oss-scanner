# How we would like reports written

## Layout and length

Markdown, concise (around one page plus minimal reproducer), with these sections
in order:

1. **Summary** -- two or three sentences stating the defect in nginx C code and
   its demonstrated security impact.
2. **Severity** -- severity level per `threat_model.md` and a one-sentence
   justification linking the demonstrated impact to the threat model criteria.
3. **Affected components** -- list the affected module(s), source files, and
   scanned commit hash.
4. **Configuration and preconditions** -- the minimal, realistic production
   `nginx.conf` required, and the untrusted input source that triggers the
   defect (for example, an HTTP/1.1, HTTP/2, HTTP/3, Stream, or Mail client,
   an upstream response, a DNS/OCSP/`auth_http` response, or a content file).
5. **Root cause** -- exact `file.c:line`, function name, and call/state
   sequence from the untrusted input entry point to the faulty operation. Quote
   the relevant C lines directly.
6. **Reproduction** -- the smallest self-contained reproducer:
   - Prefer a `Test::Nginx` `.t` script runnable with `prove`, or a minimal
     `nginx.conf` plus a client/peer script (`curl` or Python) runnable against
     `/src/objs-asan/nginx` and `/src/objs/nginx`.
   - Include the observed ASan report, crash backtrace, or concrete wrong
     response/data disclosure. Do not claim unverified impact.
7. **Suggested fix** -- see `patch_guidelines.md`.

## Style

- One root cause per report. If sibling modules share the same flaw (for
  example, across HTTP/Stream/Mail or across proxy/FastCGI/uwsgi/SCGI/gRPC),
  mention and cover them together in one report and patch.
- Start the report title with the component prefix matching nginx commit
  history (`Core:`, `Events:`, `HTTP:`, `HTTP/2:`, `HTTP/3:`, `QUIC:`, `SSL:`,
  `Upstream:`, `Proxy:`, `Cache:`, `SSI:`, `MP4:`, `JSON:`, `Stream:`, `Mail:`,
  `Resolver:`, `Control API:`, etc.).
- Calm, factual technical prose and code blocks; no CVSS vector strings or
  generic disclosure boilerplate.
