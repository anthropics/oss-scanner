# Report Guidelines

## Layout and length
Keep each report concise and focused on a single root cause, using these sections in order:
1. Summary
2. Impact and Severity
3. Affected Component and File Paths
4. Attack Scenario and Reproduction
5. Suggested Fix

## What every report should state
- The exact crate, file path, and function/symbol involved.
- The attacker's starting capabilities (e.g. unauthenticated remote Freenet peer, ordinary forum member, banned user, or invited DM participant).
- A concrete, reproducible proof of concept (ideally a Rust unit test runnable via `cargo test --locked`) demonstrating the bug.
- Whether the issue persists in contract state across merges/deltas or only affects a single local client.

## Style
- Start the report title with the crate or component name (for example: `fora-core: ...`, `topic-core: ...`, `dm-core: ...`, `fora-ui: ...`).
- Use clear, direct technical language without filler.
