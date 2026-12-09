# How we would like reports written

## Layout and length
- One to two pages, plain text or simple Markdown, with these sections in this order: Summary, Attacker position,
  Affected component, Reproduction, Root cause, Suggested fix.
- Summary: two or three sentences saying what an attacker can do and through which entry point.

## What every report should state
- The attacker's starting position, in the security model's terms: untrusted data (someone who supplies a document)
  or untrusted caller (a client of `tika-server` or `tika-grpc`).
- The configuration needed. Say explicitly whether it reproduces with the default configuration, and name every
  non-default setting or capability flag otherwise.
- The Maven module and class where the faulty code lives, and the public entry point that reaches it
  (`AutoDetectParser`, a `tika-app` command line, a `tika-server` endpoint, a tika-pipes run).
- Whether the fault is in Tika's own code or in how Tika calls a third-party library, and which library and version.
- The commit of `main` the finding was made against.
- A reproduction a maintainer can run as is: preferably a JUnit 5 test in the affected module that builds its input
  in code, otherwise an exact command line with a script that generates the input file. State the expected and the
  observed result.
- Whether the reproduction was run in the scanner environment and what it printed, or whether it is untested.

## Style
- One root cause per report. If several parsers or entry points share it, list them all in one report.
- Start the title with the module name in brackets, for example `[tika-parser-pkg-module] ...`.
- Plain, factual language. Say clearly when impact is inferred and not demonstrated.
- Trim stack traces to the frames that matter.
