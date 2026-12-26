# How we would like reports written

## Layout and length

- Keep each report concise (under one page where possible), with these sections in order:
  1. Summary
  2. Affected component and files (exact file paths and line numbers)
  3. Attacker starting position and impact
  4. Reproduction / proof of concept
  5. Suggested fix

## What every report should state

- The exact attacker starting position (e.g., arbitrary untrusted website, installed plugin without a specific permission, untrusted local process, tampered sync envelope, malicious update feed).
- Whether default settings are sufficient or a specific opt-in setting must be enabled.
- The exact entry point, call chain, and missing or bypassed check.
- A concrete, minimal proof of concept or failing unit test demonstrating the issue.

## Style

- One root cause per report; if the same bug class appears in sibling call sites, list them in the same report rather than filing duplicates.
- Start the title with the component name (e.g., `plugins/v3: ...`, `control_ops: ...`, `sync: ...`, `engine: ...`).
- Plain, direct technical prose. Avoid filler and speculative impact claims.
