# Threat Model — Fora

## What this project does and where untrusted input enters
Fora is a decentralized forum and end-to-end encrypted direct messaging application built on Freenet.

All shared state lives in Freenet WebAssembly contracts whose `validate_state`, `update_state`, `summarize_state`, and `get_state_delta` entry points execute on untrusted peer nodes across the network. Every network state, delta, summary, and CBOR payload received by a contract or by the web UI is completely untrusted attacker-controlled input.

Primary untrusted input surfaces:
- **Freenet contract states and deltas (CBOR):** Untrusted peers can submit arbitrary CBOR bytes, forged or replayed signatures, malformed structures, oversized collections, deep nesting, or conflicting CRDT merges to any of the 13 contracts (`fora-contract`, `section-contract`, `topic-contract`, `activity-contract`, `moderation-contract`, `profile-contract`, `member-contract`, `secret-contract`, `directory-contract`, `vault-contract`, `dm-contract`, `dm-inbox-contract`, `fora-blob`).
- **Cryptographic envelopes and key management:** Ed25519 / ML-DSA signatures, X25519 / ML-KEM-768 hybrid encryption, AES-GCM / ChaCha20-Poly1305 ciphertexts, Argon2id-encrypted backups and personal vaults, HD wallet derivation, invite links, and GhostKey / Viso proofs.
- **Local delegates (`fora-delegate`, `dm-delegate`):** Store private keys, forum memberships, and DM secrets on the user's local Freenet node and process serialized delegate messages from the browser UI.
- **Dioxus WASM web UI (`ui/`):** Renders untrusted forum names, usernames, markdown posts, mentions, URLs, and uploaded images from remote peers, and parses share/invite URLs and backup imports.

## Components that matter most / least
- **Highest priority (in scope):**
  - Shared contract logic and CBOR decoders: `common/` (`fora-core`), `topic-core/`, `dm-core/`, `directory-core/`, `vault-core/`, `fora-blob-core/`.
  - All 13 isolated Freenet contract crates (`fora-contract/`, `section-contract/`, `topic-contract/`, `activity-contract/`, `moderation-contract/`, `profile-contract/`, `member-contract/`, `secret-contract/`, `directory-contract/`, `vault-contract/`, `dm-contract/`, `dm-inbox-contract/`, `fora-blob/`).
  - Both local delegate crates (`fora-delegate/`, `dm-delegate/`).
  - Client-side crypto, backup, vault, image handling, markdown/URL rendering, and carry-forward migration verification in `ui/src/`.
- **Lower priority / out of scope:**
  - Pre-built `.wasm` binaries committed under `ui/public/contracts/`.
  - PowerShell/shell deploy scripts (`deploy-fast.ps1`, `publish-only.ps1`, etc.), `tools/wasm-tool/`, `docs/`, `ui/tests/` Playwright fixtures, and the `example-data` dev feature.
  - Attacks assuming the user's own local Freenet node or browser runtime is already compromised.
  - Network-layer routing, eclipse, or metadata analysis inherent to Freenet itself (outside Fora's application protocol).

## How to exercise it
Inside `/src` (offline):
- Workspace unit tests (core CRDT, authorization, crypto, CBOR, and UI logic):
  `cargo test --locked --workspace`
- WASM target compilation check for UI:
  `cargo check --locked -p fora-ui --target wasm32-unknown-unknown`
- Isolated contract and delegate unit tests:
  `CARGO_TARGET_DIR=/src/target/contracts cargo test --locked --manifest-path fora-contract/Cargo.toml --lib`
  and `CARGO_TARGET_DIR=/src/target/contracts cargo test --locked --manifest-path <crate>/Cargo.toml` for each isolated contract/delegate directory.

## How we rate severity
- **Critical:**
  - Authorization or signature verification bypass allowing an unprivileged peer to forge admin/owner actions, transfer ownership, alter roles/bans/notices/purges, overwrite another user's profile/DM/vault, or inject unverified state into a contract.
  - Cryptographic flaw allowing decryption of private forums, restricted categories, E2EE DMs, encrypted backups, or personal vaults, or recovery of private keys.
  - Stored or reflected XSS / arbitrary JavaScript execution in the web UI via untrusted markdown, links, images, or invite URLs.
- **High:**
  - CRDT merge/convergence break (e.g., permanent divergence, resurrecting purged/banned/deleted items, or permanent contract state poisoning / bricking so legitimate updates are rejected).
  - Unbounded contract state growth or missing deterministic cap enforcement enabling remote state-exhaustion DoS on a shared contract.
  - Cross-forum / cross-DM secret leakage or fail-open legacy migration accepting forged state.
- **Medium:**
  - Contract or UI panic on malformed CBOR / UTF-8 / edge-case inputs (DoS against a single request or tab without persistent poisoning).
  - Rate-limit or PoW bypass in public directory / join gates.
  - UI spoofing (e.g., impersonating owner/admin badges or misleading identity display).
- **Low:**
  - Defense-in-depth hardening, minor information disclosure, or edge cases requiring already-trusted owner/admin compromise.

## Anything to leave alone
- Do not modify or rebuild pre-built `.wasm` files in `ui/public/contracts/` in proposed patches (contract and delegate keys are derived from exact WASM bytes and rebuilt via a dedicated pinned toolchain workflow).
- Do not report missing server-side authentication on the local Freenet WebSocket API (`127.0.0.1:7509`), which is managed by the Freenet node itself.
- Do not report issues only reachable under the `example-data` or `no-sync` dev/test features.
