# Threat model: Majik Key

## What this project does and where untrusted input enters

Majik Key is a local-first TypeScript key-management library. It derives a deterministic registry of classical, post-quantum, and optional experimental Web3 keys from a BIP-39 mnemonic. It protects stored private-key material with AES-256-GCM and a passphrase-derived Argon2id vault key, and supports account serialization, recovery, migration, standalone keypair handling, MJKKEY containers, and CLI workflows.

Treat all caller-supplied values and imported artifacts as untrusted until validated. Important input boundaries include mnemonic strings and language identifiers; passphrases; account JSON and legacy account records; encrypted key slots and registry metadata; MJKKEY binary headers and CBOR payloads; standalone keypair JSON/Base64/CBOR; CLI arguments and file paths; and optional Web3 derivation inputs.

## Components that matter most / least

Highest priority:

- Entropy use, BIP-39 seed conversion, deterministic derivation, derivation versioning, and domain separation.
- Argon2id and legacy PBKDF2 handling; AES-256-GCM encryption, nonce/IV handling, authentication, and vault state transitions.
- Key registry admission, public/private key correspondence, serialization, deserialization, account recovery, migration, and compatibility behavior.
- MJKKEY framing, deterministic-CBOR parsing, bounds checks, and import/export.
- Secret lifecycle, lock/unlock behavior, zeroizing buffers, and operations that expose private material.
- CLI import/export, passphrase input, file creation, and error handling.

Optional Web3 functionality is in scope, but its experimental status should be reflected in impact and exploitability assessments. Tests, known-answer vectors, compatibility fixtures, and package entry points are relevant to security review.

Issues wholly contained within third-party dependencies should generally be reported upstream. A flaw in Majik Key's use, configuration, validation, or integration of a dependency remains in scope.

## How to exercise it

Use the repository's Vitest suite (npm test), TypeScript check (npm run typecheck), security lint (npm run lint), and build (npm run build). Focus parser and state-transition review on the corresponding tests under test/, and preserve deterministic known-answer and cross-compatibility vectors when changing derivation or serialization behavior.

## How you rate severity

- Critical: a realistic attacker can recover or derive account private keys, bypass vault authentication, defeat key derivation protections, or cause a comparable compromise of the library's primary key-confidentiality boundary.
- High: unauthorized secret disclosure, incorrect or attacker-influenced key material, authentication/integrity bypass, or a remotely triggerable memory-safety-equivalent compromise in a consuming application, with a demonstrated path and material impact.
- Medium: meaningful integrity failure, persistent account-state corruption, or denial of service/resource exhaustion through a documented untrusted-input boundary.
- Low: defense-in-depth weaknesses with constrained preconditions and limited direct impact. Include informational observations only when they identify a concrete security-relevant behavior.

Assess realistic attacker capability, required privileges, affected versions, and application exposure. Do not infer compromise from theoretical cryptographic concerns without a reproducible implementation-level path.

## Anything to leave alone

Do not report documented limitations as newly discovered vulnerabilities without showing an additional concrete impact. In particular, JavaScript cannot guarantee forensic erasure of every historical secret copy; plaintext mnemonic/dangerous exports and standalone keypair exports are intentionally unsafe formats; a valid MJKKEY container is not a sender-authenticity proof; and optional Web3 functionality is explicitly experimental. Do not treat a structurally valid file as proof of ownership or authenticity. Do not classify a vulnerability entirely inside an upstream dependency as a Majik Key source-code defect.
