# Threat model

## What this project does and where untrusted input enters

ZeroID is an OAuth 2.1 authorization server and identity service for AI agents and workloads. It registers identities,
issues short-lived signed tokens, narrows authority as agents delegate to each other (RFC 8693 token exchange), and
revokes tokens and everything derived from them. Resource servers trust its signatures and its introspection answers.
One deployment serves many tenants. A tenant is an account ID plus a project ID.

Treat as untrusted:

- every request to the public routes: `/oauth2/*`, `/.well-known/*`, and, when enabled, the AAuth routes `/ap/*` and
  `/ps/*`. The exceptions are the two admin routes named below.
- every token, client assertion, DPoP proof, HTTP message signature and attestation a caller presents
- everything fetched from a URL that a caller or tenant influences: JWKS, discovery documents, client ID metadata
  documents
- an authenticated agent or client. It may be compromised, and may try to exceed its scopes, its delegation depth, its
  lifetime or its tenant.

## The admin routes

Admin routes have no built-in authentication, by documented design (README, "Admin (protect at network layer)"). The
deployer puts them behind a network rule or the `AdminAuth` hook, and that layer vouches for `X-Account-ID` and
`X-Project-ID`. They include `POST /oauth2/bc-authorize/{id}/approve` and `/deny`, although those sit under `/oauth2/`.

- Not a vulnerability: an admin route answers without credentials, or trusts those headers, when no hook is configured.
- A vulnerability: a public route that reaches admin functionality, a request that gets past a configured `AdminAuth`
  hook, or an admin request for one tenant that reads or changes another tenant's data.

## Components that matter most / least

Most:

- `internal/service`: grants, delegation, scope ceilings, revocation, external issuers, client authentication
- `internal/handler`, `internal/middleware`: the HTTP surface, and tenant and token binding
- `internal/signing`, `internal/jwtalg`, `internal/attestation`, `internal/aauth`
- `internal/store`, `migrations`: tenant isolation in queries
- `pkg/authjwt`, `pkg/dpop`, `pkg/jwks`: libraries that other services import to verify tokens

Less, but in scope: `cli/`.

Out of scope: `examples/`, `tests/`, `docs/`, `cmd/zeroid-mockidp` and `internal/mockidp` (a test identity provider),
and vulnerabilities in third-party dependencies that ZeroID does not make reachable.

## How to exercise it

- `zeroid-dev` starts Postgres and the server on http://127.0.0.1:8899 with the sample `zeroid.yaml`. The README's
  "5-Minute Tutorial" shows how to register an agent and get tokens.
- `make test` runs the unit tests. They need no network and no Docker.
- `tests/integration` covers every grant end to end, but its `TestMain` starts Postgres with testcontainers, so it needs
  Docker and does not run in this image. It is still the best reference for how each flow is called.
- `zeroid.yaml` is a development configuration. `server.env: production` turns on startup checks that refuse unsafe
  settings. If a finding depends on a setting, name the setting and say whether production mode accepts it.

## How you rate severity

- Critical: without valid credentials, forge a token ZeroID or its libraries accept, obtain a token for another identity,
  read a signing key, or run code or SQL.
- High: cross-tenant read or write; a caller gaining scope, lifetime or delegation depth beyond its ceiling; bypass of
  client authentication, PKCE, DPoP or audience binding; a revoked token, or one derived from it, still reported active;
  SSRF that reaches internal addresses.
- Medium: secrets or tokens in logs or errors; denial of service of the whole server by one unauthenticated client with
  modest traffic; a high-severity issue that needs an unusual but supported configuration.
- Low: defence-in-depth gaps, and specification deviations with a plausible but unproven security effect.

Local JWT verification does not see revocation, by design. Only introspection and forward auth do.

## Anything to leave alone

- unsafe settings that production mode refuses to start with, and the sample credentials in `zeroid.yaml` and
  `docker-compose.yml`
- denial of service that only affects the caller, or that needs plain traffic volume
- missing rate limiting, which is left to the layer in front of ZeroID
