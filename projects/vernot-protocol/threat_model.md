# Threat model

## What this project does and where untrusted input enters
VERNOT signs and encrypts the messages AI agents send each other. A receiver checks, offline, who signed a message,
that it is unchanged, that it was meant for them and that it is not a replay. Every byte of a received message, key
record, receipt, grant or proof is untrusted until it verifies. The full model is `docs/vernot/security/THREAT-MODEL.md`
and the normative rules are Section 15 of `docs/spec/VERNOT-SPEC.md`.

## Components that matter most / least
1. `src/vernot/`: signing, verification, binary and JSON decoding, canonical JSON, encryption (BQE), replay protection.
2. `kit/vernot-py/`: the same in Python. Both must accept exactly the same messages.
3. `kit/vernot-mcp/`, `kit/vernot-gateway/` and the other kits: how they call the code above and handle keys.
4. `site/`, `examples/` and benchmarks matter least.

## How to exercise it
- `npm test`, `npm run conformance`, `npm run conformance:py`, and `pytest` in `kit/vernot-py`.
- `harness/fuzz/` holds the property tests; `test-vectors/` and `conformance/vectors/` hold good and hostile messages.
- `examples/quickstart.ts` is the shortest full round trip.

## How you rate severity
- Critical: a message, receipt or grant verifies that the key holder did not sign, or a BQE message can be read without
  the recipient's key, or a secret key leaks to a remote party.
- High: replay, wrong recipient, revoked key or downgrade accepted under default settings; a grant widened by its holder;
  the TypeScript and Python verifiers disagree about whether the same bytes are valid.
- Medium: a small input that makes a verifier hang or exhaust memory; a check that fails open only in a non-default setup.
- Low: a clean rejection with the wrong error code, or a crash on input the caller controls.

## Anything to leave alone
- Internals of `@noble/*` and `pyca/cryptography`. Report how we call them; send library bugs to their maintainers.
- Timing side channels in JavaScript, which spec 15.10 already states.
- Stolen keys, false statements signed by a real key holder, and prompt injection: documented limits in `SECURITY.md`.
