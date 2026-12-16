# How we would like reports written

## Layout and length

- One root cause per report, about one page. Sections in this order: Summary, Attacker and preconditions,
  Affected code, Reproduction, Impact, Suggested fix.
- Start the title with the affected module or library as it is named in the tree, for example
  `OCPPmulti: ...`, `libocpp: ...`, `iso15118: ...`, `EvseSecurity: ...`.

## What every report should state

- The attacker's starting position, using the classes of the threat model: vehicle side, network or CSMS,
  user at the charger, peripheral, local API client. Say whether the CSMS must be authenticated.
- The protocol and version involved (DIN SPEC 70121, ISO 15118-2, ISO 15118-20, OCPP 1.6, 2.0.1, 2.1) and
  the message or field that carries the malicious input.
- The configuration that is needed: module, config keys that differ from their defaults, and whether a sample
  configuration from `config/` already has them.
- File and function of the faulty code and the path from the external input to it.
- The commit that was scanned, and whether the code is also present in the latest release branch
  (`stable/*`) if that can be determined offline.
- Whether the reproducer ran, and what it showed (sanitizer output, crash log, test output). Say so plainly
  when a finding is based on reading the code only.

## Style

- Plain language, no marketing words. Markdown is fine; keep code and logs in fenced blocks and short.
- A reproducer that runs inside the build image without network: a unit test, a small driver, or a script
  against one of the `run-scripts` configurations.
