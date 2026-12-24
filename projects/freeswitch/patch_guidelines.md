# How we would like patches made

## Size and scope of a fix
- As narrow as possible: change only the faulty function, no refactoring, no reformatting of nearby lines.
- Never change the behaviour of an exported `SWITCH_DECLARE` function; add a new function instead.
  New values of public enums go at the end.
- If the same mistake is repeated in a sibling function or module, fix it in the same patch and say so.

## Code style
- Match the surrounding code: tabs, a space after `if`, `for`, `while` and `switch`, braces always,
  `char *name` with the `*` on the name, `/* */` comments only.
- C90 declarations: all locals before the first statement (the build uses `-Wdeclaration-after-statement`).
- Do not add a comment explaining the fix; the reasoning goes in the report.

## Tests
- Add a regression test to the nearest existing suite under `tests/unit/` (`switch_rtp.c`,
  `switch_core_media.c`, `switch_sip.c`, `test_sofia.c`, `switch_utils.c` ...) or the module's own `test/`
  directory, using the FST macros from `src/include/test/switch_test.h`.
- Do not call `fst_check_*` with an argument that has side effects; store the result in a local first.
  Do not use `fst_requires` inside a test body.
- Test comments describe the input and the expected outcome only.

## Commit message
- Against master. Subject in the form "[Core] Reject <input> <condition>" or "[mod_sofia] Fix <function>
  <behaviour>", with the component in brackets, imperative, no trailing period, and without the words
  overflow, crash, exploit, vulnerability, use-after-free or CVE.
- A short body stating which input is now rejected or handled, nothing more.
