# How we would like reports written

## Layout and length
- Under one page, with these sections in this order: Summary, Scenario, Root cause, Impact, Suggested fix.

## What every report should state
- Summary: one or two sentences in plain words saying what an attacker can do, and which guarantee in the threat
  model it breaks.
- Scenario: a concrete run you actually executed, with the input, what happened and what should have happened.
  Prefer a PHPUnit test using the fakes in `src/Testing` as the reproducer.
- Root cause: the file and line of the faulty code, explained in simple terms.
- Impact: the attacker's starting position (end user, model output steered by prompt injection, fetched content,
  remote MCP server) and the configuration needed.

## Style
- Plain, simple language, no jargon where an ordinary word works. One root cause per report. Start the title with
  the module name, for example "FileSystem: ...".
