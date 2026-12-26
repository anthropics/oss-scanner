# Threat model

The shipped security model is in `docs/security.md`. Read it first; it takes precedence over this summary.

## What this project does and where untrusted input enters
x0x is a peer-to-peer network for AI agents. The `x0xd` daemon talks QUIC to other peers and serves a local REST, WebSocket and SSE API.

- Everything received from the network is untrusted: gossip messages, direct messages, raw QUIC streams, announcements, group commits, invites, agent cards, share grants, KV and task-list deltas, and file offers. Any peer can join the network and generate its own valid identity.
- Release manifests and update downloads are untrusted until their signatures verify.
- The local API listens on `127.0.0.1`. Callers hold the durable API token, a browser session token, or a scoped rider token. A rider must never gain more than its granted scopes. A web page open in the user's browser is an attacker.

## Components that matter most
- Origin and identity checks, revocation, trust evaluation and share grants
- Direct message, group and KV handling, including sealed payloads
- `src/exec`, port forwarding and their ACLs, which are closed by default
- Authentication and scope checks in `src/server`
- Self-update: `src/upgrade` and `crates/x0x-release`

## How to exercise it
- `target/ci-hosted/x0xd` and `target/ci-hosted/x0x` are built with shipped features.
- Run tests with `cargo nextest run --cargo-profile ci-hosted --lib -E 'test(name)'`. Use `--test <file>` in place of `--lib` for an integration test. Daemon-backed tests are `#[ignore]`d.
- 23 library tests check failed writes by removing file permissions. They fail when run as root, and pass as any other user.
- Local daemons: `x0xd --name alice --api-port 12701 --no-hard-coded-bootstrap`.
- `fuzz/fuzz_targets` lists parsers that take untrusted bytes.

## How we rate severity
- Critical: remote code execution, private key disclosure, or authentication bypass by a remote peer in a default configuration. Also critical: running a command through exec without an ACL entry, or installing an update that the release key did not sign.
- High: reading encrypted direct messages or groups without authority, bypassing a revocation, privilege escalation from rider or session token to owner, or a remote crash of a default daemon with little traffic.
- Medium: resource exhaustion that needs sustained traffic, or attacks that need an already trusted contact or group member.
- Low: hardening and local information leaks with limited effect.

## Out of scope
- An attacker with root or the same local user account. Keys are not encrypted at rest by design.
- Traffic analysis: peers and relays can see topics, sizes, timing and addresses.
- Reading `SignedPublic` groups, or KV stores that do not use the `Encrypted` policy. These are public by design.
- Missing forward secrecy in legacy GSS groups.
- Test signing keys behind the `upgrade-test-signing` feature, which releases do not enable.
- Bugs that exist only in dependencies. Incorrect use of a dependency by x0x is in scope.
