# Report guidelines for Octra WebCLI

## Layout and length
- Keep each report concise and technical, with these sections in order:
  1. Summary (one paragraph naming the root cause, component, and concrete security impact)
  2. Affected code (`file:line` references at the scanned commit)
  3. Starting position and preconditions (e.g., malicious RPC node, untrusted web page in the user's browser, crafted on-chain asset/ciphertext, or untrusted local bundle)
  4. Reproduction (minimal self-contained offline script, C++ harness, or loopback HTTP/mock-RPC test)
  5. Suggested fix

## What every report should state
- The exact scanned git commit SHA.
- Whether the issue reproduces on the standard `/src/octra_wallet` / `/src/webcli` build or only under `/src/build_asan/octra_wallet`.
- Exact trust boundary crossed and any non-default flags, user interactions, or state required.
- For memory or resource issues, measured input size and observed behavior (crash trace, sanitizer log, or timing/memory reading).

## Style
- One root cause per report; group identical missing checks in the same boundary into one report rather than filing separate duplicates.
- Start the report title with the component prefix (e.g., `http:`, `wallet:`, `pvac:`, `stealth:`, `ui:`, or `cli:`).
- Plain, direct engineering prose; avoid inflated severity claims or speculative impact beyond what the reproducer demonstrates.
