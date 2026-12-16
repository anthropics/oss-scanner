# Threat model

## What this project does and where untrusted input enters
- rPGP (the `pgp` crate) is a pure Rust OpenPGP library implementing RFC 9580, with support for reading legacy RFC 4880 artifacts. Applications use it to parse, verify, decrypt, encrypt and sign OpenPGP data. The crate is `#![forbid(unsafe_code)]`.
- Treat all OpenPGP data as untrusted: binary and ASCII-armored messages, certificates (public keys), detached and inline signatures, cleartext signed messages, and secret key files, which applications import from outside.
- The entry points are the `Deserializable` constructors (`from_bytes`, `from_armor_single`, `from_armor_many`, `from_reader_*`, `from_string`) on `Message`, `SignedPublicKey`, `SignedSecretKey`, `DetachedSignature` and `CleartextSignedMessage`, plus `packet::PacketParser` and `armor::Dearmor`. Untrusted data then flows into `Message::decrypt*`, `Message::verify*`, `DetachedSignature::verify` and `verify_bindings` on keys.
- Passwords and the keys an application chooses to trust are trusted. S2K parameters inside a key or message are not.

## Specifications and reference implementations
These set the boundaries of correct behavior. A report should name the RFC section or the reference behavior it relies on.
- RFC 9580 (OpenPGP) is the primary reference for packet formats, packet sequence grammars and required checks. It obsoletes RFC 4880 (OpenPGP Message Format), RFC 6637 (ECC in OpenPGP) and RFC 5581 (Camellia in OpenPGP), which still describe legacy artifacts rPGP reads.
- RFC 9980 (Post-Quantum Cryptography in OpenPGP) covers the `pqc` feature, and draft-wussler-openpgp-forwarding covers the `draft-wussler-openpgp-forwarding` feature.
- GnuPG is the most widely deployed implementation and produces most real-world artifacts, so use it as a reference for real-world input. Where GnuPG and RFC 9580 differ, RFC 9580 decides.
- The wider OpenPGP ecosystem, such as Sequoia PGP, OpenPGP.js and the OpenPGP interoperability test suite (https://tests.sequoia-pgp.org/), shows how other implementations handle the same edge cases.

## Components that matter most / least
- Most: packet framing and parsing (`src/packet`, `src/parsing*`, partial body lengths), ASCII armor and base64 (`src/armor`, `src/base64`), and the composition of messages and keys from packets (`src/composed`).
- Most: decryption. This covers PKESK and SKESK handling, SEIPDv1 with its MDC, SEIPDv2 with AEAD, compressed data, and the streaming readers. Look for anything that releases unauthenticated plaintext or acts as a decryption oracle.
- Most: signature verification. This covers hashing of signed data and of cleartext signed text, signature subpackets, and subkey and user ID binding checks.
- Most: secret key protection: S2K (including Argon2 and iterated and salted modes) and decryption of secret key material.
- Most: the dependencies that untrusted data reaches through rPGP. rPGP's attack surface includes them, so their bugs are in scope. These are above all the cryptography crates (`rsa`, `dsa`, `ecdsa`, `elliptic-curve`, `p256`, `p384`, `p521`, `k256`, `ed25519-dalek`, `x25519-dalek`, `curve25519-dalek`, `cx448`, `aes`, `aes-gcm`, `eax`, `ocb3`, `aes-kw`, `cfb-mode`, `camellia`, `twofish`, `blowfish`, `cast5`, `des`, `idea`, `sha1-checked`, `sha1`, `sha2`, `sha3`, `md-5`, `ripemd`, `argon2`, `hkdf`, `ml-kem`, `ml-dsa`, `slh-dsa`, `num-bigint`) and the decompressors (`flate2`, `bzip2`). Their sources are in the cargo registry in the image. Show how rPGP's API reaches the bug.
- Less: key generation, encryption and signing (`MessageBuilder`, `SecretKeyParamsBuilder`). Their inputs are trusted, but output that is weak or wrong is in scope.
- In scope, behind features: `pqc`, `draft-wussler-openpgp-forwarding`, and `malformed-artifact-compat` (off by default, lenient parsing).
- Out of scope: the fuzz harnesses, benches/, examples/ and tests/.

## How to exercise it
- `cargo nextest run --all-features` runs the unit and integration tests. `cargo nextest run --release --features pqc --run-ignored ignored-only` runs the slow and data-heavy tests, as CI does. Both are pre-compiled in the image. The SKS dump tests expect exact key counts that assume the default RSA size limit, so they fail with `large-rsa` enabled. That is expected, not a bug.
- tests/ holds a large corpus of real-world and malformed artifacts: tests/openpgp (GnuPG samples), tests/openpgp-interop, tests/rfc9580, tests/malformed, tests/fuzz (past crash inputs) and more. tests/tests holds SKS keyserver dumps with many real-world certificates, used by the ignored tests.
- fuzz/ holds cargo-fuzz targets for parsing keys, messages, signatures, armor and base64, and for decryption and signing. They are built in the image with `cargo +nightly fuzz build -O --debug-assertions`. fuzz/dictionaries has libFuzzer dictionaries.
- examples/ has small programs for key generation, encryption and decryption.

## How you rate severity
- Critical: accepting a forged or modified signature or signed data, accepting modified ciphertext as authentic, or disclosing plaintext or secret key material without the key or password.
- High: a decryption or padding oracle, or a timing side channel, that recovers plaintext or key material. Also accepting a subkey or user ID binding that the primary key did not make.
- Medium: a panic, infinite loop, or unbounded memory or CPU use triggered by untrusted input. rPGP treats every panic on untrusted input as a bug.
- Low: everything else, such as a wrong error or a misleading API result without a direct security impact.
- A bug in a dependency is rated by its impact on rPGP's users, as if it were in rPGP.

## Anything to leave alone
- The Marvin timing attack on RSA decryption in the `rsa` crate. It is known and tracked upstream, see docs/SECURITY_STATUS.md.
- Support for legacy algorithms and formats (MD5, SHA-1, IDEA, CAST5, TripleDES, v3 keys, SEIPDv1) is deliberate, for reading historical data. Report flaws in how they are implemented, not that they are supported.
- OpenPGP semantics that rPGP leaves to applications: expiration, revocation, key flags and algorithm policy. Report these only where an rPGP API documents that it checks them.
