# How we would like reports written

One maintainer triages every report. Short and reproducible beats long and
complete.

## Layout and length

- One page or less. Sections, in this order: Summary, Affected component,
  Attacker position, Reproduction, Root cause, Suggested fix.
- Summary: two or three sentences - what an attacker can do, through which
  entry point, in the default configuration.

## What every report should state

- The exact file and function where the faulty code lives, and the public
  entry point that reaches it: the HTTP/WebSocket route, the rigctld or TCI
  command, or the parser entry point for radio-side frames.
- The attacker's starting position (unauthenticated network client, a web
  page in the operator's browser, a device on the serial/LAN radio path) and
  any non-default configuration the finding needs.
- A reproduction that runs as is in the scanner image: preferably a pytest
  case using the fake-radio fixtures in `tests/` (`tests/civ_fake.py`), or a
  short script plus the exact bytes/requests to send, with expected versus
  observed behaviour.
- Whether the reproduction was actually run, and what it printed.
- The commit of `main` the finding was made against.

## Style

- One root cause per report; if the same bug is reachable from several
  surfaces, list them all in the one report.
- Start the title with the component, for example
  `[web] WebSocket upgrade accepts cross-origin control session`.
- Plain, factual language. State clearly when impact is inferred rather than
  demonstrated.
