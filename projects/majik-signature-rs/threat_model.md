# Threat model: Majik Signature for Rust

## What this project does and where untrusted input enters

This native Rust crate signs and verifies content and versioned signature records, file and detached envelopes, multi-signer policies, revision chains, MJKSMAP batch manifests, and timestamp-authority attestations. It implements V1/V2 protocol behavior and algorithm-agile signature handlers.

Treat serialized records, Base64/CBOR, digest and signature bytes, envelope and detached sidecar data, signer metadata, algorithm identifiers, expected signer key sets, TSA tokens and keys, manifest path mappings, and file/stream input as untrusted at each public parsing or verification boundary.

## Components that matter most / least

Prioritize canonical payload and domain-separation rules; explicit V1/V2 version dispatch; algorithm registry purpose checks; signature verification and trusted-key matching; envelope policy and allowlist commitments; seal and revision-chain validation; TSA token parsing and scope binding; detached container and CBOR parsers; MJKSMAP entry/path handling; stream length, cancellation and resource limits; and CLI filesystem behavior.

Verification establishes cryptographic validity under the keys supplied by the caller. It does not establish real-world identity, authorization, revocation, or trusted time by itself. TSA trust requires an independently configured key. Manifest path metadata is not automatically covered by nested file signatures. Treat these documented boundaries as constraints on severity, not vulnerabilities without a separate demonstrated flaw.

Review Rust-specific ownership and secret-buffer handling, zeroization paths, filesystem containment, and CLI input/output protections. Preserve TypeScript/Rust wire compatibility and deterministic vectors. Issues wholly inside third-party dependencies should generally be reported upstream; this crate's integration defects remain in scope.

## How to exercise it

Use cargo generate-lockfile, cargo fmt --all -- --check, cargo clippy --locked --workspace --all-targets --all-features -- -D warnings, cargo test --locked --workspace --all-features, cargo doc --locked --workspace --no-deps, and cargo publish --dry-run --locked. The optional CLI is included through all-features. Existing CI also exercises platform-specific CLI filesystem behavior and selected TypeScript interoperability workflows.

## How you rate severity

- Critical: a demonstrated path to broad signature forgery/acceptance or compromise of signing secrets that defeats the crate's primary authenticity guarantees across expected deployments.
- High: signature verification bypass, algorithm substitution/downgrade, signer-policy bypass, or TSA-attestation scope/trust bypass with material impact.
- Medium: meaningful integrity failures in versioned records, manifests, file handling, or bounded resource exhaustion through attacker-controlled input.
- Low: constrained defense-in-depth weaknesses with limited direct impact.

State attacker-controlled bytes, expected trusted-key state, affected protocol version, platform, and the exact verification or decryption result. Do not overstate impact from structural checks that are not intended to authenticate content.

## Anything to leave alone

The crate does not encrypt content, establish real-world signer identity, provide revocation, or select trusted TSA identities for callers. Seals are commitments, not additional signatures. MJKSMAP file path metadata is not fully authenticated by nested signatures. Structural inspection is not verification. Documented best-effort zeroization and the absence of independent cryptographic audit are not implementation vulnerabilities by themselves.
