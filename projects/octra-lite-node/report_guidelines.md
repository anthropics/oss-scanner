# Report guidelines for Octra Lite Node

## Layout and length
- Keep each report concise, direct, and self-contained, with these sections in order:
  1. Summary (one paragraph stating the root cause, subsystem, and concrete mainnet impact)
  2. Affected code (`file:line` references at the scanned `mainnet` commit)
  3. Preconditions and starting position (unauthenticated peer/RPC client, funded account, circle deployer, or Byzantine validator stake fraction)
  4. Reproduction (minimal offline OCaml/Rust/C++ test or local loopback harness demonstrating the defect on unmodified release binaries)
  5. Suggested fix

## What every report should state
- The exact scanned git commit SHA on `mainnet`.
- The public entry point (P2P frame, BFT message, RPC route, transaction type, or worker protocol message) that reaches the faulty code under default `octra-mainnet` settings.
- For cryptographic, consensus, or VM bugs: exact expected invariant versus observed outcome, including a passing control case.
- For availability or resource-exhaustion bugs: measured input size, fee/cost to the sender, and observed CPU time, event-loop hold duration, or retained memory in the optimized release build.

## Style
- One root cause per report; consolidate sibling RPC routes or duplicated checks sharing the same underlying flaw into a single report.
- Prefix the title with the subsystem (for example, `consensus:`, `pvac:`, `zk:`, `wasmi:`, `vm:`, `circle:`, `rpc:`, `p2p:`, or `storage:`).
- Use clear, factual engineering prose without inflated severity claims beyond what the reproducer proves.
