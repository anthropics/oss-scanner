# Threat model: Majik Envelope

## What this project does and where untrusted input enters

Majik Envelope is a TypeScript SDK for bounded encrypted-message envelopes using MJKMSG. New writes use MJKMSG V1 with a hybrid ML-KEM plus X25519 key-establishment profile, HKDF-SHA-256, AES-256-GCM, deterministic CBOR, and shared or per-recipient delivery. ML-KEM-768 is the default, with optional ML-KEM-512/1024. A legacy V3 reader remains for compatibility.

Treat serialized envelope strings and binary bytes, CBOR framing, suite and key identifiers, recipient lists, identity fields, KEM public keys and encapsulations, X25519 public keys, ciphertext wrappers, declared lengths, compressed payloads, and CLI inputs as untrusted. The integrating application is responsible for establishing that identity metadata and key material belong to the same trusted account.

## Components that matter most / least

Prioritize strict version dispatch; deterministic-CBOR and Base64 canonicalization; schema and size bounds; recipient validation and deduplication; KEM and X25519 operations; hybrid secret ordering and HKDF domain/transcript binding; AES-GCM nonce and associated-data construction; recipient wrapper isolation; content authentication; compression/decompression limits; and CLI read/write behavior.

A successful decrypt authenticates the selected recipient wrapper and content ciphertext. It does not independently prove who authored the message. Sender metadata is an unsigned claim. The format does not provide replay prevention or full forward secrecy, and the shared recipient list is visible to envelope readers. Application identity resolution, replay policy, key rotation, transport authentication, and endpoint security are outside this library's direct security boundary.

The documented 64 MiB message and parser limits are important. Compression is disabled by default because of length side-channel concerns. MJKMSG V1 and legacy V3 must remain separate; parser failure must not trigger a fallback to another version. Issues wholly inside third-party cryptographic/compression dependencies should generally be reported upstream; integration defects remain in scope.

## How to exercise it

Use npm ci, npm run typecheck, npm test, npm run build, the CLI help smoke test, and the ESM export smoke test. Focus on MJKMSG specification vectors, parser-hardening tests, recipient and multi-recipient tests, authentication failures, compression bounds, and legacy V3 compatibility.

## How you rate severity

- Critical: an attacker can recover recipient private material or bypass hybrid key establishment/AEAD so that protected message plaintext is exposed or accepted without authentication.
- High: recipient isolation failure, authenticated ciphertext/wrapper forgery, suite downgrade/substitution, or a cross-recipient key-confusion flaw with material impact.
- Medium: parser/serialization integrity failure, replay-like state confusion where an application security property is violated, or denial of service/resource exhaustion through untrusted envelopes.
- Low: constrained defense-in-depth issues with limited direct impact.

State the attacker's ability to control envelope bytes, required key access, selected suite/version, affected API and observed plaintext/authentication result. Separate sender-authentication or replay requirements belonging to the application from protocol implementation defects.

## Anything to leave alone

MJKMSG does not authenticate sender identity, prevent replay, provide full forward secrecy, hide ciphertext lengths or traffic patterns, or protect plaintext after decryption on a compromised endpoint. Sender metadata is not a signature. Structural parsing and inspection do not prove ciphertext authenticity. Shared recipient lists are visible. Compression is opt-in and has known side-channel considerations. Do not report these documented limitations as new vulnerabilities without demonstrating a distinct implementation flaw.
