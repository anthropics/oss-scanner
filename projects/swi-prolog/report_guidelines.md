# How we would like reports written

Reports are read by a very small team. Keep the prose under 200 words, not
counting the reproducer, its output and the patch.

## Layout and length

Use these sections, in this order:

1. Summary: what is wrong and what an attacker gains, in two or three
   sentences, with the severity and one sentence to justify it.
2. Affected code: file, function and git submodule (`packages/...`) if any, and
   the Prolog predicate that reaches it.
3. Untrusted input: where the data comes from and why a correct program passes
   it to this predicate. For a sandbox issue, show that `safe_goal/1` accepts
   the goal.
4. Reproduction: a minimal, self-contained Prolog file or `swipl` command and
   the output observed. For memory errors, include the top of the
   AddressSanitizer report. Say which of the two builds were tried.
5. Suggested fix: the patch, or one sentence if there is none.

## Style

- Plain text or simple Markdown. No tables, no emphasis.
- One root cause per report. Mention other places with the same mistake in that
  report.
- Start the title with the component: `pl-fmt.c: ...`, `sgml: ...`,
  `library(sandbox): ...`.
- No CWE numbers, CVSS scores, background on the bug class or general advice.
- State what was not checked. Do not claim impact that the reproducer does not
  show.
