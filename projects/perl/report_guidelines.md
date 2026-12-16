# How we would like reports written

Reports are read by a small volunteer security team. Write only what is needed
to reproduce, understand and fix the bug. Every sentence must state a fact
about this bug.

## Layout and length

As short as the bug allows. The prose (everything except the reproducer
script, the output observed, the patch and the `perl -V` output) should
normally be under 200 words; a simple bug needs far fewer. This is a ceiling,
not a target: do not fill space. Most sections are one or two sentences.

Use exactly these sections, in this order, and no others:

1. Summary: two or three sentences saying what is wrong and what an attacker
   gains.
2. Affected component: the file and function, and the Perl feature or core
   module API that reaches it. For code under `cpan/` or `dist/`, name the
   CPAN distribution.
3. Untrusted input: where the data comes from and why a correct program would
   pass it to this feature. If the issue is in a category that
   `perlsecpolicy` excludes, say why it is reported anyway (for example the
   threat model puts blead-only issues in scope).
4. Reproduction: a minimal, self-contained Perl script and the exact command
   line, followed by the output observed (for memory-safety bugs, the top of
   the AddressSanitizer report). Say which builds it was run on and the
   result on each. The script must exit 1 when the bug is present and 0 when
   it is not, so it can be used to check a fix; when the bug kills the process, have the script run the triggering
   code in a child perl (`$^X`) and test how the child ended. For availability
   findings, give the input size, the wall time and the growth order.
5. Affected versions: the stable series affected, established with
   `git tag --contains` and `git show v5.NN.M:path` (otherwise "release
   status not checked"), and the commit that introduced the bug.
6. Suggested fix: the patch, or a sentence describing one.
7. Build: the full output of `perl -V` for each build tried.

## Leave out

- CWE identifiers, CVSS scores or vectors, OWASP categories, and any other
  taxonomy or scoring. State the severity as one word (low, medium, high or
  critical) with one sentence of justification, in the summary.
- Background on what Perl, the module or the bug class is. We know.
- Generic impact statements ("could potentially lead to arbitrary code
  execution"), and any claim about exploitability that the reproducer does
  not show.
- Generic advice: remediation boilerplate, best practices, recommendations to
  users, references to external articles.
- Introductions, conclusions, restating the summary, disclaimers, and
  descriptions of how the bug was found.
- Tables, emoji, bold or italic emphasis, and nested bullet lists.

## Style

- Plain text or simple Markdown: headings, short paragraphs, code blocks.
- One root cause per report.
- Start the title with the component, for example `pp_pack.c: ...`,
  `regexec.c: ...` or `Data::Dumper: ...`.
- If you can show the faulty code is new since the last stable release, put
  `[blead-only]` at the very start of the title, before the component, and
  make "Blead-only: not in any released version." the first line of the
  summary, with the evidence. Do not use the tag on a guess.
- If something is not known, say so in one sentence. Do not guess or pad.
