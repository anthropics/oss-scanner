# Threat model: Majik File for Rust

## What this project does and where untrusted input enters

This native Rust SDK creates, reads, migrates, and streams encrypted MJKB file containers. New writes default to MJKB V4, using deterministic-CBOR metadata, ML-KEM-768, HKDF-SHA-256, AES-256-GCM, authenticated chunk records, and a final authenticated manifest. The reader also supports legacy V1-V3 containers. Optional features include a native CLI and Tauri path-based integration.

Treat container bytes, CBOR structures, declared lengths, recipient identities and key material, KEM encapsulations, encrypted records, final manifests, compressed Zstandard frames, migration metadata, stream inputs, staging sinks, file paths, and CLI arguments as untrusted at their public boundaries.

## Components that matter most / least

Prioritize version dispatch and deterministic-CBOR framing; bounds and allocation checks; recipient identity binding and deduplication; ML-KEM encapsulation; HKDF transcript composition and key separation; AES-GCM nonce, associated data, and authentication; chunk sequence/counter checks; final-manifest validation; truncation and trailing-byte rejection; Zstandard frame restrictions and expansion limits; cancellation and transactional staging; filesystem/path containment; and CLI/Tauri output publication.

Plaintext must not become visible at the destination until every record and the final manifest authenticate, declared lengths and digest match, decompression completes, and exact end-of-input is confirmed. Review in-memory, streaming, CLI, and Tauri paths separately. Caller-provided identity/key material must be treated as trusted only when the caller has established its provenance.

V1/V2 compatibility decryption has documented unauthenticated clear metadata; successful body decryption does not authenticate legacy filenames or other clear fields. Treat this as a known protocol limitation unless a distinct implementation flaw causes additional impact. Fuzz targets, deterministic conformance fixtures, and TypeScript/Rust CLI interoperability tests are security-relevant. Issues wholly inside third-party dependencies should generally be reported upstream; integration defects remain in scope.

## How to exercise it

Use cargo fmt --all -- --check, cargo clippy --workspace --all-targets --all-features -- -D warnings, cargo test --workspace --all-features --locked, cargo run --locked --features cli --bin mjkb -- --version, and cargo doc --workspace --no-deps. The all-features build requires the Linux Tauri/WebKit development packages installed by the Dockerfile. The repository also contains fuzz and cross-language interoperability workflows; evaluate those when their extra toolchains and fixtures are available.

## How you rate severity

- Critical: an attacker can recover recipient secrets, bypass authenticated decryption, or cause unauthenticated plaintext to be published through a reachable API in a way that defeats the core confidentiality boundary.
- High: recipient isolation/key-wrap bypass, AEAD or final-manifest authentication bypass, cross-container/key confusion, or a path-handling flaw enabling material unauthorized file disclosure or overwrite.
- Medium: parser or migration integrity failure, transactional-output failure with bounded impact, or denial of service/resource exhaustion through untrusted containers or compression.
- Low: constrained defense-in-depth issues with limited direct impact.

Identify attacker-controlled bytes, required recipient/key access, affected format version, platform and feature flags, and the exact plaintext or filesystem outcome. Do not treat a valid signature trailer or a structurally valid container as proof of trusted sender identity.

## Anything to leave alone

Best-effort zeroization cannot guarantee removal of compiler, allocator, register, OS, or upstream-library copies. V1/V2 clear metadata is not authenticated by the content AEAD tag. A signature trailer is separate evidence and requires an independently trusted verifier. A configured plaintext or expansion limit is an application resource policy. Do not report these documented limitations or the absence of an independent cryptographic audit as implementation vulnerabilities without a separate demonstrated flaw.
