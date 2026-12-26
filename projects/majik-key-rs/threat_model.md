# Threat model: Majik Key for Rust

## What this project does and where untrusted input enters

This crate is a native Rust key-management library. A BIP-39 mnemonic deterministically derives classical and post-quantum key material, with optional experimental Web3 keys. Stored private material is encrypted using AES-256-GCM and an Argon2id-derived vault key. The crate also implements account migration, portable JSON and MJKKEY formats, standalone keypair import/export, and an optional CLI.

Treat mnemonics, passphrases, serialized account JSON, legacy records, key-registry entries, encrypted key slots, MJKKEY framing and CBOR payloads, standalone keypair files, CLI arguments, and file paths as untrusted at their respective input boundaries.

## Components that matter most / least

Prioritize entropy and deterministic derivation; BIP-39 handling and domain separation; Argon2id and legacy PBKDF2 parameters; AES-GCM nonce, authentication, and vault transitions; public/private key correspondence; registry admission and compatibility; MJKKEY framing and bounded CBOR parsing; secret ownership, zeroization, lock/unlock and exports; and CLI passphrase/file handling.

The cryptographic core is intended to forbid unsafe Rust. The optional CLI has a separate terminal interaction boundary; review any unsafe code there independently and do not assume it is reachable from the library core. Optional Bitcoin/Ethereum functionality is experimental. TypeScript interoperability fixtures and known-answer vectors are security-relevant.

Issues wholly inside third-party crates should generally be reported upstream. A flaw in this crate's use or integration of a dependency remains in scope.

## How to exercise it

Use cargo fmt --all -- --check, cargo clippy --workspace --all-targets --all-features -- -D warnings, cargo test --workspace --all-features --locked, and cargo doc --workspace --no-deps. The optional CLI tests are enabled through the cli feature. Preserve shared TypeScript/Rust vectors and serialized-format compatibility tests.

## How you rate severity

- Critical: a realistic attacker can recover or derive private keys, bypass vault authentication, or otherwise compromise the primary key-confidentiality boundary.
- High: unauthorized secret disclosure, key substitution or derivation integrity failure, vault authentication bypass, or a demonstrated verification/ownership bypass with material impact.
- Medium: persistent account-state corruption, meaningful integrity failure, or denial of service through malformed untrusted input or excessive resource use.
- Low: constrained defense-in-depth weaknesses with limited direct impact.

State attacker capabilities, required account/key state, affected versions, and a reproducible path. Do not overstate impact from an unexploitable theoretical condition.

## Anything to leave alone

Zeroization is best-effort and cannot guarantee erasure of compiler, register, allocator, OS, or upstream-library copies. Dangerous mnemonic/private-key exports are intentionally plaintext. MJKKEY structure does not authenticate the sender. Falcon compatibility is intentionally opaque and not a usable Rust key slot. Bitcoin and Ethereum support is explicitly experimental. Do not report these documented limitations as new vulnerabilities without an additional concrete flaw.
