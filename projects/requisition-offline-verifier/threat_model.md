# Threat model

## What this project does and where untrusted input enters

These are offline verifiers for the signed records of Requisition, a system in which a person approves an AI agent's action
before it runs. Someone who does not trust the issuing server uses them to check a record, a chain or a checkpoint against
public keys they obtained separately.

Untrusted input: every record, arguments file, checkpoint, proof and release file given to a verifier. Trusted input: the
public key file and the policy options the user passes.

## Components that matter most / least

- Most: `verifier/` (Python) and `elixir/lib/` (the Hex package `requisition_receipt_verifier`).
- Also in scope: `verifier/verify_release_sums.py` and `tools/check-kit-archive.py`, which users run on downloaded releases.
- `verifier/vendor/` is a third-party ML-DSA verifier in pure Python. A fault that makes it accept a bad signature is in scope.
- Out of scope: `interop/`, and test fixtures and keys under `record/`, `conformance/` and `checkpoint-vectors/`. Those keys are
  published evaluation keys.

## How to exercise it

- `sh pass-test.sh`, `sh tamper-test.sh`, `sh checkpoint-test.sh` and `sh conformance/run.sh`, from the root folder.
- `mix test --max-cases 4`, from `elixir/`.
- `conformance/cases/` holds records with the expected answer for each, and is a good source of inputs to mutate.

## How you rate severity

- Critical: a verifier passes a record, chain, checkpoint or release that was forged or altered, or code runs from an input file.
- High: a verifier passes a record that the given policy (signer, floor, post-quantum requirement, cutover time) must refuse, or
  the Python and Elixir verifiers disagree on pass or refuse for the same input.
- Medium: a small input makes a verifier use unbounded time or memory, or crash with no verdict.
- Low: a refusal with the wrong code, or a message that misleads.

## Anything to leave alone

- Side channels: the verifiers hold no secret.
- An attacker who controls the public key file or the policy options.
- `DEGRADED (lab)` with exit code 8 on the shipped records. It is deliberate.
