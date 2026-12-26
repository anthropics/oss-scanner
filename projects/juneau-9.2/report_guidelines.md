# How we would like reports written

## Layout and length
- Under one page, with these sections in this order: Summary, Affected versions, Reproduction, Suggested fix.
- One root cause per report. Start the title with the module name (for example `juneau-marshall`, `juneau-rest-server`).

## What every report should state
- The affected module and class, and the public API or REST entry point that reaches the faulty code.
- The configuration needed to reach it (default settings, or a specific setting turned on).
- A minimal reproduction as a short JUnit test or a plain `curl` command against a small servlet.
- Whether the behavior is reachable from a default configuration. Say so plainly when it needs a non-default setting or a trusted caller.

## Style
- Plain text, no Markdown tables.
- State facts and uncertainty directly. If a finding is a hardening suggestion and not a defect, label it as one.
