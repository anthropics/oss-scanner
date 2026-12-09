# How we would like reports written

## Layout and length

Keep it short: under one page, technical facts only. Use these sections, in
this order:

1. Summary: two or three sentences saying what is wrong and what an attacker
   gains.
2. Affected component: the file and function, and the public Ruby API that
   reaches it.
3. Reproduction: a minimal, self-contained Ruby script and the exact command
   line, followed by the output observed (for memory-safety bugs, the top of
   the AddressSanitizer report).
4. Versions tested: the output of `ruby -v` for each build tried, and whether
   YJIT was on.
5. Suggested fix: the patch, or a sentence describing one.

## What every report should state

- Where the untrusted data comes from and why a correct program would pass it
  to this API.
- The documentation checked for that API, and that it does not already warn
  about this use.
- For availability findings: the input size, the wall time, and the growth
  order.
- Whether the reproducer was run on the default build, the ASAN build, or both.

## Style

- Plain text or simple Markdown. No tables, no CVSS score, no CWE list.
- One root cause per report.
- Start the title with the component, for example `String#unpack: ...` or
  `ext/zlib: ...`.
- Do not overstate severity or speculate about exploitability beyond what the
  reproducer shows.
