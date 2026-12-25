# Threat model

## What this project does and where untrusted input enters
saorsa-mls implements group messaging based on a subset of RFC 9420 (MLS) with post-quantum algorithms. The x0x network uses it for encrypted groups. The README describes the crate as experimental.

Welcomes, commits, proposals, key packages and application messages are untrusted, whether they come from outsiders, removed members or current members. The delivery service can drop, replay and reorder messages.

## Components that matter most
- `treekem.rs`, `treekem_group.rs` and `key_schedule.rs`: the TreeKEM plane, which new code should use
- `member.rs` and `protocol.rs`: identity checks and message decoding
- `crypto.rs`: signatures, KEM use, nonces and replay protection
- `group.rs`: the legacy shared-secret plane, still in scope for confidentiality and authentication

## How to exercise it
- Run `cargo test --all-features`.

## How we rate severity
- Critical: a non-member reads group messages, or anyone forges a message or commit as another member.
- High: a removed member reads messages sent after the removal, a member joins or removes others without authority, or TreeKEM loses forward secrecy or post-compromise security.
- Medium: a member can break the group state for others, a replayed message is accepted, or crafted input causes a panic.
- Low: hardening, and differences from RFC 9420 with no security effect.

## Out of scope
- No forward secrecy or post-compromise security in the legacy `MlsGroup` plane. This is documented.
- Lack of wire compatibility with other MLS implementations.
- A current member leaking content that it is allowed to read.
- Bugs that exist only in dependencies.
