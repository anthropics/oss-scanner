# Threat model

## What this project does and where untrusted input enters
saorsa-pqc wraps ML-KEM, ML-DSA and SLH-DSA implementations (the `fips203`, `fips204` and `fips205` crates) and adds symmetric encryption, hashing, key derivation, HPKE and random number generation. Network software calls it directly.

Assume that public keys, ciphertexts, signatures, nonces and serialized values come from an attacker. Secret keys and seeds come from the caller.

## Components that matter most
- Key, ciphertext and signature decoding, including length checks
- Verification and decapsulation, and how failures are reported
- The random number generator and its health checks
- HPKE, combined KEM encryption and AEAD nonce handling
- Zeroization, and secret-dependent timing in this crate's own code

## How to exercise it
- Run `cargo test --locked --all-features`.
- `tests/nist_vectors` has official test vectors. `benches/ct_verification` measures timing.

## How we rate severity
- Critical: accepting a forged signature, recovering a secret key or shared secret, or predictable random output in a default configuration.
- High: nonce reuse caused by this crate, a practical remote timing leak of secret data, or undetected ciphertext tampering.
- Medium: a panic on attacker-controlled input, or secrets left in memory where the API promises to clear them.
- Low: hardening, and API designs that are easy to misuse.

## Out of scope
- Power, electromagnetic and fault attacks.
- Bugs that exist only in the `fips203`, `fips204` or `fips205` crates. Incorrect use of them is in scope.
- Deterministic key generation from a weak seed that the caller supplied.
