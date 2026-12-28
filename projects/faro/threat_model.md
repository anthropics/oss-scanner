# Threat model: FARO

## What this project does and where untrusted input enters
FARO is the public append-only transparency log of the ÁGORA voting system. It is written in Go on top of Tessera and serves the C2SP tlog-tiles API, with signed checkpoints. A Next.js explorer in `web/` lets anyone check that an encrypted ballot is in the log and that the log was never rewritten. Its value is that anyone can verify the log without trusting the operator, so the integrity of the log, of its proofs and of what the explorer tells a visitor is the security goal.

Untrusted input enters in these places:
- `cmd/faro-log`: `POST /add` takes an arbitrary entry body from the network (size-limited); `GET /checkpoint` and `GET /tile/...` are public read endpoints over the log's files; `GET /health` is public.
- `internal/log`: appending entries, tile and checkpoint handling, and the checkpoint signing key.
- `cmd/faro-verify`: the verification CLI reads checkpoints and proofs fetched from a log it does not trust, and a key file for `keygen`.
- `web/`: the explorer fetches the checkpoint, tiles and proofs from the log in the visitor's browser and decides what to show as valid.
- `internal/config`: configuration read from environment variables and files.

## Components that matter most / least
- Most: `internal/log` and `cmd/faro-log` (append-only behaviour, no way to rewrite or remove an entry, checkpoint signing), `cmd/faro-verify` and `web/lib/checkpoint.ts` (verification of checkpoints and of inclusion and consistency proofs).
- Also in scope: the HTTP handlers, the configuration, the container and the CI/CD configuration (`Dockerfile`, `web/Dockerfile`, `web/nginx.conf`, `.github/`, `deploy/`) where it can affect the integrity of what is published.
- Least: `cmd/release-notes` and `internal/version` (release tooling).
- Out of scope: vulnerabilities in third-party dependencies with no demonstrable exploitation path in this project, volumetric denial of service, findings from automated scanners without an impact analysis, and social engineering.

## How to exercise it
- `go test ./cmd/... ./internal/...` runs the Go suite; it needs no network. Do not use `./...`: it descends into `web/node_modules`.
- `go build ./cmd/...` builds `faro-log`, `faro-verify` and `release-notes`.
- `faro-log` serves `POST /add`, `GET /checkpoint`, `GET /tile/...` and `GET /health`; its storage is a directory of files and it needs a signing key from its configuration.
- The explorer: `cd web && npm ci && npm run lint && npm run typecheck`, then `npm run build`. `node_modules` is installed in the image.

## How you rate severity
- Critical: any way to modify, reorder, remove or hide an entry that was accepted; a checkpoint, inclusion proof or consistency proof that verifies although it is not valid, or a forged one that the CLI or the explorer accepts; disclosure or misuse of the checkpoint signing key; anything that lets an entry be acknowledged with an index and then not be in the log.
- High: the explorer or `faro-verify` showing a proof as valid without verifying it, or showing a verification failure in a way that cannot be told apart from success; a bypass of an input limit on `POST /add` that lets one request exhaust memory or disk; path traversal or arbitrary file read or write through the tile or checkpoint paths; stored or reflected script injection in the explorer.
- Medium: a panic or hang in the CLI or the handlers reachable from a single crafted input; incorrect cache headers on mutable resources such as the checkpoint; missing validation that does not yet reach the log's integrity.
- Low: hardening and defence-in-depth issues without an attack path.
- A finding needs a concrete request, entry or proof that shows the effect. Without one, rate it no higher than low. Volumetric denial of service is out of scope; resource exhaustion from one crafted request is not.

## Anything to leave alone
- The repository is source-available (audit only, non-commercial). Do not suggest relicensing.
- `POST /add` is not authenticated by the Go service; access to it is restricted by the deployment in front of it, and what an anonymous caller can append is a design question rather than a finding. Report what a caller can do to entries that are already in the log.
- The health endpoint is public by design and publishes the release version and the short build commit.
