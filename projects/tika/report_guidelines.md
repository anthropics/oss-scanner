# How we would like reports written

## Layout and length
- One to two pages, plain text or simple Markdown, with these sections in this order: Summary, Attacker position,
  Affected component, Reproduction, Root cause, Suggested fix.
- Summary: two or three sentences saying what an attacker can do and through which entry point.

## What every report should state
- The attacker's starting position: someone who supplies a document (untrusted data), or a client of `tika-server`
  or `tika-grpc`. Callers are expected to be trusted; for a caller finding, name the operator limit or setting that
  did not hold.
- The configuration needed. Say explicitly whether it reproduces with the default configuration, and name every
  non-default setting or capability flag otherwise.
- The Maven module and class where the faulty code lives, and the public entry point that reaches it
  (`AutoDetectParser`, a `tika-app` command line, a `tika-server` endpoint, a tika-pipes run).
- Whether the fault is in Tika's own code or in how Tika calls a third-party library, and which library and version.
- The commit of `main` the finding was made against.
- A reproduction a maintainer can run as is: preferably a JUnit 5 test in the affected module that builds its input
  in code, otherwise an exact command line. State the expected and the observed result.
- The reproducer input itself wherever possible: the exact bytes of the file or request, attached or inline as
  base64, with the SHA-256 and the script that generates it. Keep the input as small as it can be.
- Whether the reproduction was run in the scanner environment and what it printed, or whether it is untested.

## Style
- One root cause per report. If several parsers or entry points share it, list them all in one report.
- Start the title with the module name in brackets, for example `[tika-parser-pkg-module] ...`.
- Plain, factual language. Say clearly when impact is inferred and not demonstrated.
- Trim stack traces to the frames that matter.
