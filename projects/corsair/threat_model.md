# Threat model

## What this project does and where untrusted input enters
Corsair is a TypeScript library that an application embeds to connect AI agents to third-party services (Slack, Gmail, GitHub, Stripe and about 700 more, one plugin package each under `packages/<plugin>/`). It stores each tenant's OAuth tokens and API keys in the application's own database, encrypted with envelope encryption (a key-encryption key wraps per-account data-encryption keys). It receives and verifies those services' webhooks, and exposes their APIs to agents through the SDK, a CLI (`packages/cli`) and an MCP server (`packages/mcp`, `packages/corsair/mcp`). Untrusted input enters through:

- **Inbound webhooks** (`packages/corsair/webhooks`, `packages/corsair/core/webhooks`, each plugin's webhook handlers): request bodies and headers from the Internet. Signature-verification bypass, accepting a webhook for the wrong tenant (`tenant-match.ts`, `tenant-links.ts`), handshake/challenge abuse, and replay are in scope.
- **OAuth flows** (`packages/corsair/oauth`, `packages/corsair/core/auth`, `packages/corsair/hub/managed-oauth.ts`): `state`, PKCE, redirect handling and token exchange. CSRF, token theft, open redirects, and binding one user's grant to another tenant are in scope.
- **Hub delivery and signed tokens** (`packages/corsair/hub/`, especially `signing/`, `delivery*.ts`, `credentials-delivery.ts`, `connect-*`): credentials and connect links delivered from the hosted hub or a browser to the user's server. Forged or replayed signed tokens, CORS mistakes, and credentials delivered to the wrong account are in scope.
- **Third-party API responses**: plugin clients parse responses from external services; a malicious or compromised service must not be able to read other tenants' data or credentials, or run code.
- **Agent and model input**: tool calls arriving through the MCP server, the permission/approval system (`packages/corsair/permissions`, `core/permissions`) and the HTTP review server (`packages/corsair/http.ts`). Model output is attacker-controlled (prompt injection). Bypassing an approval requirement, or calling an endpoint the permission policy forbids, is in scope.
- **Tunnels** (`packages/corsair/tunnel`, `hub/tunnel`): traffic forwarded from a public URL to a local server.
- **CLI**: `packages/cli` loads the user's `corsair.ts` and writes files; path traversal or command injection from remote content is in scope.

## Components that matter most / least
- Most: credential storage and encryption (`core/auth/encryption.ts`, `key-manager.ts`), tenant isolation (every place an account or tenant id selects data or keys), webhook verification and tenant matching, OAuth, hub signing and delivery, permissions/approval, the MCP server.
- Less: individual plugins' endpoint wrappers that only forward requests to their API, `packages/studio`, `packages/ui`.
- Out of scope: `www/` (marketing site), `docs/`, `demo/`, `explorer/`, `scripts/` (repository tooling), test files, and vulnerabilities entirely inside third-party dependencies unless Corsair code makes them reachable.

## How to exercise it
- `packages/corsair`, `packages/cli`, `packages/mcp` and the adapters they use are built to `dist/`; plugin packages are installed but not built (run `pnpm --filter @corsair-dev/<plugin> build` to build one). Tests are jest files next to the sources (`packages/corsair/tests/`, `packages/<plugin>/*.test.ts`); run `pnpm --filter <package> test`. Postgres tests are skipped (`SKIP_PG_TESTS=1`); the default tests use an in-memory or SQLite database. Plugin `*.integration.test.ts` files call live APIs and will fail offline.

## How you rate severity
- Critical: reading or using another tenant's credentials or data; decrypting stored secrets without the key-encryption key; unauthenticated remote code execution; forging webhooks or hub-signed tokens that the server accepts under default configuration.
- High: webhook signature bypass for a single plugin; bypassing a permission policy or approval requirement; OAuth CSRF or token theft; credentials written to logs or error messages returned to the caller.
- Medium: denial of service from a single request (unbounded memory, ReDoS); webhook replay where the provider sends a timestamp but it is not checked; open redirect.
- Low: issues that need the developer to opt into clearly unsafe configuration, or need an attacker who already holds the key-encryption key or database access.

## Anything to leave alone
- Do not report that the application developer did not authenticate their own routes around Corsair's handlers; Corsair does not own the application's backend.
- Do not report that a third-party API itself returns more data than needed.
