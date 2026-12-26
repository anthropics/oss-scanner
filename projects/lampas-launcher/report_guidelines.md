# How we would like reports written

## Layout and length

Concise Markdown (around one page plus a minimal reproducer), with these sections in order:

1. **Summary** - two or three sentences stating the defect and its concrete security impact.
2. **Severity** - rating per `threat_model.md` and a one-sentence justification.
3. **Affected crates and platform scope** - list the crate(s), whether Linux, Windows, or both are affected, and the scanned commit hash.
4. **Preconditions and attacker position** - attacker starting position (remote server, local unprivileged process, malicious file, etc.) and required configuration.
5. **Root cause** - exact `crate/src/file.rs:line`, function name, and call path from the untrusted input to the faulty operation.
6. **Minimal reproduction** - prefer an offline Rust `#[test]` or `#[tokio::test]` in the matching `crates/lampas-launcher-core/tests/*.rs` file using loopback sockets or `tempfile::TempDir`, or a static proof of concept for `#[cfg(windows)]` code paths.
7. **Suggested fix** - see `patch_guidelines.md`.

## Style

- One root cause per report.
- Prefix the title with the component (`core/auth:`, `core/policy:`, `core/sync:`, `core/config-patch:`, `core/runtime:`, `core/diagnostics:`, `gpui:`, `packaging:`).
- Plain, factual prose without CVSS vector strings or generic disclosure boilerplate.
