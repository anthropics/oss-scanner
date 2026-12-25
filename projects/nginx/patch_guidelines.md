# How we would like patches made

## Scope and design

- Prefer a clean, proper fix at the right architectural boundary (for example,
  validating input where it is parsed or fixing pool/connection/request
  lifetime ownership) over a superficial symptom check, while keeping churn
  proportional and focused on one logical issue.
- Check sibling modules or protocol handlers for the same defect (for example,
  HTTP vs. Stream vs. Mail, or `proxy` vs. `fastcgi`/`uwsgi`/`scgi`/`grpc`) and
  fix matching sites together when they share the root cause.
- Do not mix unrelated refactoring, reformatting, or renames into the fix.
- All compiler warnings must stay clean (`-Werror` is enabled by default).

## C code style (nginx style)

- 4 spaces for indentation; never use tabs.
- Maximum 80 characters per line; no trailing whitespace.
- Add a blank line after a closing brace `}` before the next statement.
- Order local variable declarations at the top of a block by type name length
  (shortest to longest) and align variable names vertically.
- Name functions, structs, and variables after surrounding nginx conventions
  (`ngx_*`, `ngx_http_*`, `ngx_stream_*`, `ngx_mail_*`, `ngx_quic_*`).
- Comments: ASCII only, added sparingly, explaining *why* something non-obvious
  is done rather than repeating what the code does.

## Tests

- Add a focused `Test::Nginx` (`.t`) regression test that fails before the fix
  and passes after it, verified against both `/src/objs-asan/nginx` and
  `/src/objs/nginx`.

## Commit message

- Target branch: `master`.
- Subject line: present tense, component prefix (`Core:`, `Events:`, `HTTP:`,
  `HTTP/2:`, `HTTP/3:`, `QUIC:`, `SSL:`, `Upstream:`, `Proxy:`, `Cache:`,
  `Stream:`, `Mail:`, `Resolver:`, etc.), at most 72 characters, no trailing
  period.
- Blank line, followed by a concise body wrapped at 72 characters explaining
  what was wrong, why it happened, when it was introduced (8-char commit hash
  if applicable), and why this fix is right (citing the relevant RFC section
  when applicable).
