# Threat model

Background for this file, in the repository: `docs/audit/` (external review package: `README.md` scope and ranked focus
areas, `architecture.md` trust model and threat table T1–T13, `data-flows.md`, `limitations.md`, `build-and-test.md`) and
`SECURITY.md`.

## What this project does and where untrusted input enters

Tamga Network is a trust network for digital credentials built on the EU digital identity profiles (eIDAS 2.0 / EUDI ARF):
SD-JWT VC and ISO/IEC 18013-5 mdoc credentials, OpenID4VCI 1.0 for issuance, OpenID4VP 1.0 (HAIP profile, DCQL,
`direct_post.jwt`, Digital Credentials API) and ISO 18013-5/-7 for presentation, X.509 for institutional identity and
**signed, versioned trust lists** (ES256 JWS, ETSI TS 119 612 / TS 119 602 views) plus an append-only anchor log as the root of
trust. The network operates no wallet; it publishes the lists that wallets, issuers and verifiers rely on, open-source libraries
(`@tamga-network/*` on npm) and a reference verifier service.

Every party pins the fingerprint of the root list (LOTL) signer out of band; everything else is untrusted until verified against
that pin. A verification returns one of three values, ACCEPTED / REJECTED / INDETERMINATE; an infrastructure failure must be
INDETERMINATE, never ACCEPTED (and never REJECTED).

Assume all of the following input is attacker-controlled:

- **Presentations from wallets** reaching a verifier: SD-JWT VC + disclosures + KB-JWT, mdoc DeviceResponse (CBOR/COSE),
  encrypted responses (JWE `direct_post.jwt`, ISO 18013-7 Annex C HPKE), zero-knowledge proofs — `packages/verifier`,
  `packages/sd-jwt`, `packages/mdoc`, `packages/core` (selective-disclosure structure resolver).
- **OpenID4VP request objects and relying-party data reaching a wallet**: signed request objects (JAR, `x509_hash` client id),
  DCQL queries, registration certificates and their status, response URIs, DC API origins — `packages/wallet-core`.
- **Issuance traffic**: credential offers and issuer metadata reaching a wallet (`packages/wallet-core`); token, PAR, DPoP
  proofs, proof JWTs, wallet attestations and `tx_code` reaching an issuer (`packages/issuer`).
- **Trust lists fetched from the network**: Tamga list JWS, anchor log lines, external EU lists (LOTL / TL XML with XMLDSig,
  LoTE JSON) — `packages/trust`. A malicious external list signer and a network attacker who can replay old lists are in the
  model.
- **Status list tokens** (IETF Token Status List, JWT and CWT, zlib-compressed bitstrings) fetched from issuers.
- **Credentials signed by a registered but malicious issuer**: malformed payloads, huge status lists, prototype-pollution keys,
  deeply nested CBOR/JSON.
- **HTTP endpoints of the reference verifier** `apps/verify` (Fastify): presentation API, result access, DC API test page,
  example site, terminal endpoints, HTML output.
- **Registry source files** and command-line arguments of the trust list publisher `apps/trust-publisher` (operator input;
  lower exposure, but what gets signed must be exactly what was validated).
- **Onboarding tool** `packages/onboard` (CLI and local MCP server, stdio): file paths, URLs and metadata fetched from an
  institution's own endpoints; it must never write outside its output folder or leak private keys.

Assets: integrity of trust lists and anchor log; issuer signing and status keys (held by the caller's KMS/HSM, not by this code);
correctness of the verification result; holder personal data (must reach only the registered relying party and only what was
approved); unlinkability (per-site pseudonyms; no credential hash or personal data in any public artefact, log, status URI or
list); availability of status and list endpoints.

## Components that matter most / least

Most (ranked as in `docs/audit/README.md` §2):

1. Verification pipeline and fail-closed behaviour: `packages/verifier/src/verify.ts`, `steps.ts`, `request.ts`, `branches.ts`,
   `status-cache.ts`; `packages/sd-jwt/src/verify.ts`; `packages/mdoc/src/mdoc.ts`. Holder binding (KB-JWT / DeviceAuth),
   `nonce` / `aud` / `sd_hash`, replay, presentation-to-request binding, response decryption, per-fetch request branches.
2. Trust list loading and `TrustSource` (the only interpreter of list files): `packages/trust/src/loader.ts`, `jws.ts`,
   `trust-source.ts`, `store.ts`, `xmldsig.ts`, `tl-reader.ts`, `lote-reader.ts`. Signer pinning, rollback protection,
   freshness, federation of external lists, the project's own XML canonicalisation and XMLDSig verification (no third-party
   XML security library), signature wrapping.
3. Wallet-core decision logic: `packages/wallet-core/src/oid4vp.ts` (`verifyRequestObject`, `checkRp`, `matchDcql`,
   `respond`), `wrprc.ts`, `wrprc-status.ts`, `trustlist.ts`, `status.ts`, `dc-mdoc.ts`. Can a relying party obtain more data
   than its registration certificate covers, bypass the user's approval, or redirect the response?
4. Issuer flows: `packages/issuer/src/oid4vci.ts`, `authcode.ts`, `dpop.ts` (PAR + DPoP binding, token and refresh-token
   binding to the client instance key, proof JWT and nonce handling, wallet attestations, `tx_code`).
5. Parsers under hostile input: the project's own strict CBOR codec and COSE (`packages/mdoc/src/cbor.ts`, `cose.ts`), SD-JWT
   disclosures, status list decompression (zlib bombs), ETSI XML (XXE, entity expansion), JSON trust lists.
6. Privacy invariants: no personal data in logs, trust lists, anchor log or status URIs; pseudonym derivation
   (`packages/verifier/src/pseudonym.ts`).
7. Reference verifier service `apps/verify`: result access, rate limiting (`rate-limit.ts`), CSP and HTML output
   (`html.ts`), DC API origin handling, terminal endpoints (`routes/`).
8. Trust list publisher `apps/trust-publisher`: correctness of what gets signed, registration certificates and their status
   list.

Less: `packages/core` helpers outside the structure resolver, `packages/schemas` (catalogue build), `packages/zk`
(wallet-side prover wrapper; native libraries are not in the repository), `packages/onboard`, `apps/_shared`.

Out of scope:

- `contracts/` (Solidity, chain stage), `apps/chain-indexer`, `network/` (Besu test-network scripts and RPC proxy) and the
  `trust:chain-*` publisher commands: the chain is designed as a later projection of the signed lists and is **not running in
  production**. Its contracts are a separate npm project, not installed in this image.
- `examples/`, `conformance/` (vectors and runner), `tools/zk-circuit`, `ops/` (development PKI generator), `scripts/`,
  `docs/`, `arf/` (documentation site sources), `.github/`.
- Test files (`*.test.ts`), except when a test shows that a security check is not actually exercised.
- Vulnerabilities that live entirely in third-party dependencies, unless Tamga code makes them reachable.
- Wallets listed on the network (including any wallet app or wallet provider service) and the operator's private services:
  they live in other repositories.

## How to exercise it

- The image has run `npm ci`, `npm run setup` and `npm run build:packages`. Setup generated a throw-away development PKI
  (`ops/pki/`, `ops/pki-sandbox/`), the schema catalogue (`packages/schemas/dist`) and signed trust lists with anchor log
  (`apps/trust-publisher/dist`, `dist-test`, `dist-sandbox`). It works offline; run `npm run setup` again if a test reports
  missing or stale fixtures.
- Whole suite: `npm test` (vitest; unit, integration, conformance, property/fuzz and example tests). One file:
  `npx vitest run packages/verifier/src/verifier.test.ts`. Type check: `npm run typecheck`.
- Tests import the TypeScript sources directly (aliases in `vitest.config.ts`); a reproducer is best written as a vitest file
  next to the affected source (`packages/<pkg>/src/*.test.ts`, `apps/<app>/test/*.test.ts`).
- Property / fuzz tests (fast-check): `packages/{sd-jwt,mdoc,wallet-core,verifier,trust}/src/property.test.ts`; more runs with
  `FC_RUNS=5000 npx vitest run packages/*/src/property.test.ts`, fixed seed with `FC_SEED=<n>`.
- End-to-end issuance → presentation → verification against the generated lists: `packages/verifier/src/*e2e*.test.ts`,
  `examples/examples.test.ts`.
- Reference verifier: `npm run verify` (port 4004) after `npm run setup`.
- Trust list publisher CLI: `npx tsx apps/trust-publisher/src/cli.ts <build|verify|status|...>`.
- Three files start child processes and are slow; run them alone if they time out:
  `npx vitest run apps/trust-publisher/test/cli.test.ts apps/trust-publisher/test/tl119612.test.ts packages/verifier/src/zk/zk.test.ts`.

## How you rate severity

- **Critical**: a verifier, wallet or issuer reaches a positive trust decision it must not reach under default configuration:
  a forged or tampered credential or presentation is ACCEPTED (issuer signature, certificate chain to a listed issuer for the
  credential's type, holder binding via KB-JWT / mdoc DeviceAuth, `nonce` / `aud` / `sd_hash` binding, replay of a
  presentation); an infrastructure failure or a parser error becomes ACCEPTED; a trust list, external list or anchor entry not
  signed by the pinned signer is accepted (including XML signature wrapping or canonicalisation confusion); a wallet sends a
  presentation to an unregistered or spoofed relying party, or without the user's approval; remote code execution or arbitrary
  file write.
- **High**: revocation / status check bypass (a revoked or suspended credential, registration certificate or wallet
  attestation treated as valid, a status token from an unpinned signer accepted, reading the wrong bit); trust list rollback
  below the remembered version; a registered relying party obtaining claims outside its registration certificate (DCQL
  `claim_sets` / `credential_sets`, mdoc namespaces) or redirecting the response; issuer token, refresh-token or DPoP binding
  bypass, or a credential issued to a key the wallet does not hold; personal data written into a public artefact, log, status
  URI or trust list; prototype pollution from credential or list data; XSS or result-access bypass in `apps/verify`.
- **Medium**: denial of service from a single hostile input (CBOR / JSON / XML nesting, zlib or entity-expansion bombs,
  unbounded memory, ReDoS), rate-limit bypass in `apps/verify`; a bystander forging a decline of someone else's presentation;
  linkability beyond what `docs/audit/limitations.md` already accepts.
- **Low**: issues that need an integrator to opt out of a security input explicitly (the APIs take an explicit `"none"` for
  that), or information leaks without personal data or key material.
- A REJECTED result for valid input (false negative) is a bug, not a vulnerability, unless an attacker can trigger it for
  other users at scale (then medium, as denial of service).

## Anything to leave alone

- Keys and certificates under `ops/pki/`, `ops/pki-sandbox/` and the generated lists under `apps/trust-publisher/dist*` are
  development / test fixtures created by `npm run setup` (or committed sandbox certificates). They are never used in
  production; do not report them as leaked secrets.
- Known limitations recorded in `SECURITY.md` and `docs/audit/limitations.md` are accepted by design: a single trust list
  signing key and single operator (the anchor log makes a rollback visible but does not prevent it); revocation latency (status
  republished every few minutes, a status token valid up to 6 hours); zero-knowledge presentations cannot check revocation
  (short-lived copies, verifier policy flag `accept_unrevocable_zk`); linkability when verifiers collude on the same credential
  copy; institution keys held by the operator in the sandbox test network. Report them only with a concrete impact beyond what
  those documents state.
- Everything listed as out of scope above, in particular the chain stage (`contracts/`, `apps/chain-indexer`, `network/`).
