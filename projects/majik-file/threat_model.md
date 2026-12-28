# Threat model: Majik File

## What this project does and where untrusted input enters

Majik File is a TypeScript SDK for creating, reading, migrating, and streaming encrypted MJKB file containers. New writes use MJKB V4 with deterministic-CBOR metadata, ML-KEM-768 recipient key establishment, HKDF-SHA-256, AES-256-GCM, chunk records, and an authenticated final manifest. The library reads legacy V1-V3 formats.

Treat encrypted container bytes, framing and CBOR metadata, declared lengths, recipient identities and public keys, encapsulations, ciphertext records, final manifests, compression frames, migration metadata, stream readers/writers, filesystem paths, and CLI arguments as untrusted. The application supplies identity material and remains responsible for key trust and storage.

## Components that matter most / least

Prioritize version dispatch and framing; deterministic-CBOR parsing and bounds; recipient deduplication and identity binding; ML-KEM encapsulation handling; HKDF transcript construction and key separation; AES-GCM nonce and associated-data construction; chunk counters and final-manifest authentication; truncation, trailing data and ordering checks; Zstandard single-frame validation and expansion limits; streaming cancellation and transactional staging; legacy migration; and CLI file/path handling.

Plaintext must not be published until all records, final manifest, digest, lengths, decompression and end-of-input checks succeed. Review all in-memory and streaming paths separately. An application-provided identity is only as trustworthy as the source from which the application obtained it.

Legacy V1/V2 encrypted-body authentication does not authenticate all clear JSON metadata. This is a documented compatibility limitation and should not be reported as a new flaw without showing a separate bypass or impact. Issues wholly inside upstream cryptographic or compression dependencies should generally be reported upstream; integration defects remain in scope.

## How to exercise it

Use npm ci, npm run typecheck, npm test, npm run build, the CLI version smoke test, ESM export smoke test, and npm pack --dry-run. Focus on protocol-version parsers, CBOR and container hardening, streaming tests, compression tests, migration fixtures, and CLI tests.

## How you rate severity

- Critical: an attacker can recover recipient secrets, bypass authenticated decryption, or cause unauthenticated plaintext to be accepted/published in a way that compromises the core confidentiality boundary at scale.
- High: recipient isolation/key-wrap bypass, AEAD or manifest authentication bypass, cross-container/key confusion, or a path-handling flaw that yields material unauthorized file disclosure or overwrite.
- Medium: parser or migration integrity failures, meaningful denial of service/resource exhaustion, unsafe output publication under constrained conditions, or compression-limit bypass.
- Low: constrained defense-in-depth issues with limited direct impact.

Explain attacker-controlled container bytes, required recipient/key access, affected format versions, the exact plaintext or filesystem outcome, and reproducible steps. Distinguish cryptographic authentication failures from application authorization or storage-policy concerns.

## Anything to leave alone

Majik File does not create accounts, persist identity keys, upload files, or provide a storage provider. The caller must establish identity trust and set suitable file-size and resource limits. A valid ciphertext structure is not proof of sender identity. V1/V2 clear metadata is not authenticated by the AEAD tag. The in-memory facade has a documented plaintext ceiling; large workflows should use bounded streaming APIs. Do not report these documented boundaries as vulnerabilities without demonstrating an additional implementation defect.
