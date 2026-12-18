# Threat Model — TotalDrop Core

## What this project does and where untrusted input enters
TotalDrop Core (`totaldrop-crypto`, `totaldrop-proto`, `totaldrop-core`, `totaldrop-l10n`) is a post-quantum hybrid end-to-end encrypted peer-to-peer file transfer engine written in memory-safe Rust (`unsafe_code = "forbid"`).

All network inputs, rendezvous mailbox messages, relay frames, transfer share links (`https://totaldrop.app/r#...`, `totaldrop://...`), CBOR wire payloads, peer-supplied filenames/paths, STUN/PCP/NAT-PMP packets, and peer error/label strings are treated as fully adversarial.

## Components that matter most
- `crates/totaldrop-crypto`: Suite `TD0` cryptographic primitives — CPace PAKE over `ristretto255`, Ed25519 + X25519 + post-quantum `ML-KEM-768` hybrid handshake (`Noise XXpsk3`), 4-word SAS derivation, `MailboxCipher` / `Sealer` / `Opener`, and `EntryCipher` streaming `ChaCha20-Poly1305`.
- `crates/totaldrop-proto`: Deterministic RFC 8949 CBOR wire parser (`wire.rs`), share-link / transfer-code parser (`TransferCode::from_link`, invisible Unicode & Bidi stripping), relay challenge/batch/probe framing (`relay.rs`), PCP/NAT-PMP codecs (`portmap.rs`), and NFC path-confinement (`SafePath`, `validate_path`).
- `crates/totaldrop-core`: Async Tokio transport engine, rendezvous WebSocket client, QUIC (raw Ed25519 keys via `quinn` + `rustls` RFC 7250), direct + STUN + relay racing, and resumable verified file/directory streaming.
- `crates/totaldrop-l10n`: Untrusted-string Bidi isolation and safety-critical localization gating (`l10n/status.json`).

## How to exercise it
- Run `cargo test --locked --workspace` for unit and protocol conformance tests across all four crates.

## Severity rubric
- **Critical:** Cryptographic break (key recovery, MITM bypass, nonce reuse, SAS spoofing, post-quantum downgrade), path traversal escaping the destination directory (`SafePath` bypass), or arbitrary file overwrite.
- **High:** Authentication/authorization bypass in rendezvous/relay framing, memory exhaustion / OOM from untrusted CBOR/relay/link inputs, or parser panics reachable from remote peers.
- **Medium:** Protocol state machine DoS, Bidi/control-character injection bypassing sanitization, or non-deterministic CBOR acceptance.
- **Low:** Minor spec deviations without direct security impact.

## Out of scope
- Denial of service purely by raw volumetric network flooding.
- Attacks requiring an already-compromised local device or OS kernel.
