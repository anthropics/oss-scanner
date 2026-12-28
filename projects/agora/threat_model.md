# Threat model: ÁGORA

## What this project does and where untrusted input enters
ÁGORA is an end-to-end verifiable electronic voting system written in Go. Ballots are exponential ElGamal ciphertexts with zero-knowledge validity proofs; the tally is homomorphic and the result is decrypted with a threshold of authorities. Ballot secrecy and tally integrity are the whole purpose of the project.

Untrusted input enters in four places:
- `crypto/` (`ballot`, `elgamal`, `group`, `threshold`, `zkp`): every ballot, ciphertext, curve point, scalar, proof and partial decryption that arrives from a voter, a voting station or an authority must be treated as attacker-controlled until it has been decoded and verified.
- `internal/election`: the election manifest and the submissions of partial decryptions, which decide when a result may be published.
- `internal/ceremony` and `cmd/agorakit`: the operator CLI reads and writes key-ceremony files (shares, commitments, public key) on disk.
- `cmd/agora-api`: the HTTP API (currently health endpoints and a JSON 404 for any other path).

## Components that matter most / least
- Most: `crypto/` and `internal/election`. A flaw there can break ballot secrecy or change a result.
- Also in scope: `internal/ceremony`, `cmd/agorakit`, `cmd/agora-api`, and the CI/CD and container configuration (`.github/`, `Dockerfile`, `deploy/`) where it can affect the integrity of published artifacts.
- Least: `cmd/release-notes` and `internal/version` (release tooling).
- Out of scope: vulnerabilities in third-party dependencies with no demonstrable exploitation path in this project, volumetric denial of service, findings from automated scanners without an impact analysis, and social engineering.

## How to exercise it
- `go test ./...` runs the whole suite; it needs no network. Many packages have property and negative tests for malformed proofs and points.
- `go build ./cmd/...` builds `agora-api`, `agorakit` and `release-notes`. `agorakit keygen` and `agorakit ceremony dealer|verify` exercise key generation and the verifiable dealer.
- `agora-api` listens on a configurable address and answers `GET /health` and `GET /v1/health`.

## How you rate severity
- Critical: anything that links a vote to its voter, reveals a plaintext vote or a private key or share, lets a forged, invalid or replayed ballot be counted, alters or forges a tally or a published result, or lets a result be published without the required valid decryption proofs.
- High: a verifier that accepts an invalid zero-knowledge proof, point, scalar or partial decryption; a non-constant-time operation or a weak or predictable randomness source on secret material; a missing check that lets a malicious authority or station bias the key or the tally without detection.
- Medium: a panic, unbounded allocation or hang reachable from untrusted input in a verification or decoding path; a missing validation that does not yet reach a security property.
- Low: hardening and defence-in-depth issues without an attack path.
- A memory-safety issue is not expected in pure Go code; report `unsafe` or cgo use if you find it. Volumetric denial of service is out of scope; algorithmic denial of service from one small crafted input is not.
- A finding needs a concrete input or sequence of calls that shows the effect. Without one, rate it no higher than low.

## Anything to leave alone
- The repository is source-available (audit only, non-commercial). Do not suggest relicensing.
- Do not report the absence of features the documentation lists as planned (for example the authentication of voters or the voting machine); report problems in what exists.
- Test vectors and fixtures under `testdata/` are public by design.
