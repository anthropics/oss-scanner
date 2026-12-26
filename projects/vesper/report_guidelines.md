# How we would like reports written

## Layout and length

Under one page. Sections in this order: **Summary**, **Where** (file/function/endpoint), **Attacker position** (what the attacker controls and what deployment assumptions are needed), **Reproduction**, **Impact**, **Suggested fix**. Plain Markdown, no tables.

## What every report should state

- The exact function, route, or parser involved and the missing check or mishandled input.
- Preconditions: local vs. exposed deployment, `VESPER_BACKEND`, configured env vars (`VESPER_WORKSPACE`, `VESPER_INGEST_ALLOW_PRIVATE_URLS`, etc.).
- Concrete reproduction: a failing Rust test (`cargo test`) or a minimal request/input. For SSRF or sandbox issues, state the resolved address or path reached.
- Confirmed facts only; mark untested claims as "not verified".

## Style

- One root cause per report; do not bundle unrelated findings.
- Start the title with the component, e.g. `knowledge.rs: redirect to private address bypasses SSRF guard`.
- Be direct and brief; quote only the code needed to show the flaw.
