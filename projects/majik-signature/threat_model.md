# Threat model: Majik Signature

## What this project does and where untrusted input enters

Majik Signature is a TypeScript SDK for versioned content signing and verification, file and detached signature envelopes, multi-signer policies, batch manifests, streaming workflows, and timestamp-authority integration. V2 is the default signing profile; V1 remains available for compatibility.

Treat signature JSON, V1/V2 records, CBOR values, envelopes, detached sidecars, signer and algorithm metadata, public keys, manifest paths and hashes, TSA tokens and responses, file bytes, and streams as untrusted input. The trust boundary also includes the caller-supplied expected signer keys and TSA trust configuration.

## Components that matter most / least

Prioritize canonical signing payload construction; version dispatch and rejection of unsupported or mismatched formats; signature and digest verification; algorithm-handler registration and purpose checks; trusted-key matching; signer allowlists and envelope policy commitments; seal and revision-chain validation; detached container parsing; MJKSMAP structure, paths and content mapping; stream bounds and cancellation; TSA token parsing and verification; file embedding; and CLI handling.

A successful signature check proves verification under the public keys supplied to the operation. It does not independently establish a real-world identity, authorization, revocation status, or trusted time. A signer key embedded in an envelope is not an independent trust anchor. TSA and external anchor trust depends on caller-supplied configuration. Treat these as documented trust boundaries rather than defects unless an implementation bypass is demonstrated.

V1/V2 compatibility behavior and cross-language or wire-format vectors are in scope. Issues wholly inside upstream cryptographic dependencies should generally be reported upstream; SDK integration and misuse-resistant API defects remain in scope.

## How to exercise it

Use npm ci, npm run typecheck, npm run lint, npm test, npm run build, and npm run test:package. Focus on parser, CBOR, detached-envelope, file-handler, CLI, manifest, and hardening tests. Preserve protocol compatibility tests and known-answer fixtures.

## How you rate severity

- Critical: a demonstrated path to key disclosure or broad, attacker-controlled forgery/acceptance of signatures that defeats the library's core authenticity guarantees across expected deployments.
- High: verification bypass, algorithm downgrade/substitution, signer-policy bypass, or trusted timestamp/manifest integrity bypass with material impact and realistic attacker control.
- Medium: meaningful parser/manifest integrity failure, resource exhaustion through an untrusted-input boundary, or a defect that undermines a constrained documented security property.
- Low: constrained defense-in-depth issues with limited direct impact.

Identify attacker-controlled bytes, required trusted-key/configuration state, affected protocol versions, and the exact verification result an application would observe. Avoid treating untrusted embedded keys as proof of identity.

## Anything to leave alone

The SDK does not encrypt content or decide application authorization, signer identity, key revocation, or external TSA trust. A self-reported timestamp is not independently trusted time. A seal is not an additional digital signature. MJKSMAP path/hash metadata is not automatically authenticated by nested file signatures. Parsing or structural inspection is not cryptographic verification. Do not report these documented boundaries as vulnerabilities without demonstrating a separate implementation flaw.
