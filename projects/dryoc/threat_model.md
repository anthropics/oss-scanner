# Threat model: dryoc

## What this project does and where untrusted input enters

dryoc is a pure-Rust cryptography library, published on crates.io and, with Python bindings, on PyPI. It has two Rust
APIs: the Classic API (`src/classic/`, `crypto_*` functions that match libsodium's semantics and wire formats) and the
typed "Rustaceous" API (the top-level modules). It covers authenticated encryption, boxes and sealed boxes, encrypted
streams, X25519 and key exchange, Ed25519, ML-DSA, SLH-DSA, ML-KEM-768, X-Wing, hashes, XOFs, MACs, KDFs, Argon2
password hashing, and guarded, locked memory.

It is a library: no network listener, no command-line tool, no file access. Applications pass it bytes that came from
somewhere else. Treat these as attacker-controlled:

- Ciphertexts, tags, nonces and stream headers, associated data, and the order, truncation and replay of stream chunks.
- Peer public keys, KEM ciphertexts, signatures, and the messages being verified.
- Every byte string given to a parser: the `from_bytes` constructors, serde and wincode deserialization, encoded points,
  and public keys.
- Encoded password-hash strings, to the extent that parsing one must never be memory-unsafe or panic.
- In the Python bindings, the type, format, strides and length of any buffer, and other threads that use the same
  object.

An attacker may also measure the time an operation takes and may share a CPU cache with the process.

Trusted: the application's own code, the secret keys and seeds it supplies, the Argon2 costs it picks, the operating
system's random number generator, and anyone who can already read or write the process's memory.

## Components that matter most / least

Most important:

1. Code that decides whether to accept something: tag comparison, Ed25519, ML-DSA and SLH-DSA verification, point and key
   validation (canonical encodings, low-order points, the ML-KEM encapsulation key check), ML-KEM implicit rejection,
   and the secretstream state machine.
2. Non-test `unsafe`: SIMD and assembly kernels, protected memory, the wincode schemas, and zeroization. Every use is
   listed with its justification in `src/unsafe_code.rs`.
3. Agreement between backends. Each primitive can have portable, AVX2, AVX-512, NEON, SVE2 and WebAssembly `simd128`
   kernels, chosen at runtime with the `std` feature and at compile time without it. All must give the same result for
   every length, alignment and carry pattern. A rare wrong carry in a field or polynomial kernel is a security bug.
4. Secret-dependent branches or memory addresses in `src/edwards25519`, `src/fe25519`, `src/scalarmult_curve25519.rs`,
   `src/mlkem`, `src/mldsa`, `src/slh_dsa`, `src/poly1305`, and the code that handles keys around them.
5. The Python bindings in `python/src`, which run parts of their work with the thread detached from the interpreter and
   declare that they do not need the GIL.

Less important but in scope: hashing and KDF glue, `#![no_std]` builds, and the optional `simd_backend` feature.

Out of scope: `benchmarks/`, `tests/`, `fuzz/`, `examples/`, `release.py`, CI configuration, and
`src/keccak/keccak3_aarch64.py` (its output, `keccak3_aarch64.rs`, is in scope). Flaws that lie wholly inside a
dependency (curve25519-dalek, sha2, keccak, subtle, zeroize, getrandom, PyO3, wincode) belong to that project. Report
one here only if dryoc misuses the dependency. libsodium and PyNaCl are used only by tests.

## How to exercise it

Everything below works offline in the image; the crates, Python packages and toolchains are already fetched.

- Rust tests: `cargo nextest run --cargo-profile ci --features wincode_0_6`. Many compare dryoc with libsodium 1.0.22,
  which a dev-dependency compiles; `src/native_test_util.rs` has safe wrappers for the C functions.
- `no_std` with `alloc`: `cargo nextest run --cargo-profile ci --no-default-features --features alloc`. CPU kernels are
  then chosen at compile time, for example with `RUSTFLAGS=-Ctarget-feature=+avx2,+bmi2` on x86-64.
- All features, including portable SIMD: `cargo +nightly nextest run --cargo-profile ci --all-features`.
- Fuzzing: `cargo +nightly fuzz list`, then `cargo +nightly fuzz run <target>`. The targets compare dryoc with
  independent implementations. Some have boundary-length seeds; pass `fuzz/seeds/<target>` after the corpus directory.
- Miri: `cargo +nightly miri nextest run --no-default-features --features std,serde,base64,wincode_0_6 --profile
  miri-smoke`. Miri cannot check protected-memory page permissions, call libsodium, or run the AArch64 kernels.
- Python: `cd python && uv run --locked pytest`. `python/.venv` holds the built extension, and `uv run` rebuilds it when
  the Rust sources change.

The best reproducer is a Rust or Python test that uses the public API and compares the result with libsodium, a
published test vector, or the portable backend. State the CPU features and Cargo features it needs. For a timing
finding, show the secret-dependent branch or address in optimized assembly, or give a measurement; Rust source that
looks variable-time is not enough, and neither is a debug build.

`COMPATIBILITY.md` lists the deliberate differences from libsodium. `AGENTS.md` has the project's rules for
cryptographic and `unsafe` code.

## How you rate severity

- **Critical**: an attacker who controls only untrusted inputs can recover a secret key, forge a signature or tag, or
  decrypt; verification accepts something it must reject in a way that enables forgery; memory corruption that such
  inputs can reach through a safe API; predictable keys or nonces from the library's own generators.
- **High**: a wrong result for valid inputs on any supported CPU (one backend disagrees with another or with the
  specification); a nonce repeated by an API that manages nonces itself; unverified plaintext handed to the caller as if
  it were authentic; a missing check that gives a shared secret an attacker can compute; a demonstrated
  secret-dependent timing or cache leak of long-term key material; undefined behavior reachable from safe code, even
  without an exploit.
- **Medium**: a panic, abort, or memory use out of proportion to the input when parsing or verifying untrusted bytes; a
  secret-dependent timing difference in optimized code with no demonstrated recovery of a secret; a data race in the
  Python bindings; guard pages, locking or page permissions that silently do not take effect.
- **Low**: a secret left in memory where the documentation or surrounding code says it is wiped; acceptance of a
  non-canonical encoding with no further consequence; a mismatch with libsodium that is not in `COMPATIBILITY.md` and
  has no security effect.

One root cause is one finding, even when it is reachable through the Classic, Rustaceous and Python APIs.

## Anything to leave alone

- Ed25519 verification is variable-time on purpose. Its inputs are public.
- ML-DSA signing repeats a varying number of times, as FIPS 204 specifies. ML-KEM and ML-DSA matrix sampling branches on
  values derived from a public seed.
- Argon2id's memory access pattern depends on the password by design after its first half pass.
- Ed25519 signatures are deterministic. libsodium's optional nondeterministic mode is not implemented.
- Like libsodium, ML-KEM decapsulation does not check the hash of the encapsulation key stored in the secret key.
- The secretstream padding quirk is kept for compatibility with libsodium.
- Classic functions, and typed APIs that take an explicit nonce, leave nonce uniqueness to the caller.
- `crypto_scalarmult`, sealed boxes and bare KEMs do not authenticate the peer. `PUBLIC_KEY_APIS.md` says what each API
  proves.
- Verifying a password hash runs at the cost stored with that hash. Applications must not accept hashes from an attacker.
- Secret values that the compiler leaves in registers or stack spill slots cannot be wiped reliably from Rust. Report
  only a copy that the code itself puts in memory and does not wipe.
- Documented panics: a failing system random number generator, and a protected allocation that cannot be made.
- Physical attacks, fault injection, power analysis, and speculative execution are out of scope.
- The absence of an independent audit or of FIPS validation is documented and is not a finding.
