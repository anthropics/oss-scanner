# How we would like patches made

## Scope and design

- Prefer a clean, proper fix at the right architectural boundary (for example,
  validating input where it is parsed or fixing lifecycle ownership) over a
  superficial symptom check, while keeping churn proportional and focused on one
  logical issue.
- **Dual-engine parity**: many external modules and bindings have both an
  `njs_*.c` and a `qjs_*.c` implementation (`external/`, `nginx/`). When fixing
  a bug in one, check whether the counterpart has the same defect and fix both.
- Do not mix unrelated refactoring, reformatting, or renames into the fix.
- All compiler warnings must stay clean (`-Werror` is enabled by default).

## C code style (NGINX / njs style)

- 4 spaces for indentation; never use tabs.
- Maximum 80 characters per line in C and JS files; no trailing whitespace.
- Add a blank line after a closing brace `}` before the next statement.
- Order local variable declarations at the top of a block by type name length
  (shortest to longest) and align variable names vertically.
- Name functions, structs, and variables after surrounding NGINX / `njs`
  conventions (`ngx_js_*`, `ngx_qjs_*`, `njs_*`, `qjs_*`).
- Comments: ASCII only, added sparingly, explaining *why* something non-obvious
  is done rather than repeating what the code does.

## Tests

- Add a focused regression test that fails before the fix and passes after it:
  - For NGINX module bugs (`nginx/`): add or extend a test in `nginx/t/*.t` and
    verify under both default and `js_engine qjs;` modes.
  - For runtime module bugs (`external/`, `src/`): add a test in `test/` (such
    as `test/js/*.t.mjs`, `test/webcrypto/`, `test/xml/`) or `src/test/`.

## Commit message

- Target branch: `master`.
- Subject line: present tense, component prefix (`Fetch:`, `Modules:`, `HTTP:`,
  `Stream:`, `XML:`, `WebCrypto:`, `QuickJS:`, `Core:`), at most 72 characters,
  no trailing period.
- Blank line, followed by a concise body wrapped at 72 characters explaining
  what was wrong, why it happened, when it was introduced (8-char commit hash if
  applicable), and why this fix is right (citing the relevant RFC section when
  applicable).
