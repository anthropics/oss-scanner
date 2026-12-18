# Threat model

## What this project does and where untrusted input enters

Traceway is a self-hostable error tracking and observability platform (traces, logs, metrics, exceptions, session replay, uptime monitors, on-call). It has a Go/Gin backend (`backend/`), a SvelteKit SPA dashboard (`frontend/`, served by the backend) and a Go CLI and MCP server (`cli/`). One backend instance serves many organizations, each with many projects and members. Traceway Cloud runs this same code with many unrelated tenants on one instance, so a crossing between organizations or projects is the worst outcome.

Untrusted input enters through:

- **Telemetry ingest**, authenticated only by a project token, which is public in practice (it ships inside browser and mobile apps): `POST /api/report` (gzipped JSON), OTLP/HTTP `POST /api/otel/v1/{traces,metrics,logs}` and `/api/otel/v1development/profiles`, `POST /api/recordings` (session replay), `POST /api/otel/v1/opamp` (OpAMP protobuf polls). Everything in these payloads (stack traces, attribute maps, log bodies, replay events, span names) is attacker-controlled and is later rendered in the dashboard to members of the organization.
- **Anonymous endpoints**: login, registration, password reset, invitations, OAuth device flow and authorization-code + PKCE flow (`/api/auth/*`, `/api/oauth/*`, dynamic client registration), the tokenized page-acknowledge link (`/api/ack/:token`), public status pages (`/api/status/:slug`, custom domains), shared dashboards (`/api/embedded-dashboards/*`, JWT in the URL fragment).
- **Authenticated dashboard API** (`/api/*`), reached with a dashboard JWT, a personal access token (`twp_` read / `tww_` write), or a device-flow access token. Members have roles (`owner`, `admin`, `user`, `readonly`) plus per-project overrides.
- **Query languages** evaluated on the server: PromQL (`/api/prometheus/:projectId/...`, dashboard widgets) and LogQL (`/api/loki/:projectId/...`), translated into SQL against ClickHouse, SQLite or DuckDB.
- **MCP server** at `/mcp` and `/mcp/write`.
- **Synthetic runner API** (`/api/runners/*`), shared-secret bearer.
- **Uploads**: source maps, status-page logos, Grafana dashboard imports.

## Security goals

- A project token can only write telemetry into its own project. It must never read data or reach the dashboard API.
- A member of organization A can never read or change anything in organization B, and a member can never reach a project outside their organization. Per-project `readonly` overrides must block writes.
- Agent credentials (PATs, device-flow tokens, OAuth tokens) only reach routes in the allowlist in `backend/app/middleware/agent_routes.go`. A write needs the `traceway:write` scope and the organization's agent write opt-in.
- Anonymous viewers of a status page or shared dashboard see only what that page or link exposes (no metric names, saved filters, internal error messages or other widgets).
- Telemetry rendered in the dashboard must not execute script (stored XSS from ingest is the main client-side risk).
- Query-language input must not escape into raw SQL or read another project's rows.

## Components that matter most / least

Most important:
- `backend/app/middleware/` (auth, agent gate, project/organization access, transactional and body guards)
- `backend/app/controllers/` and `backend/app/services/authserver/` (OAuth, device flow, PATs, refresh-token rotation)
- `backend/app/controllers/clientcontrollers/`, `otelcontrollers/`, `opampcontrollers/` (ingest parsing, gzip, protobuf)
- `backend/app/promquery/`, `backend/app/logquery/` and `backend/app/repositories/` (SQL building)
- `frontend/src/` wherever telemetry, markdown (post-mortems) or user-supplied names are rendered
- `cli/pkg/mcpserver/` and the MCP mount

Less important but in scope: the CLI's local credential storage, `backend/cmd/traceway-runner`.

Out of scope: `website/`, `docs/`, `examples/`, `testing/`, `benchmarks/`, `diagrams/`, `cli/test/evals/`, test files, and the placeholder credentials in `docker-compose*.yml`.

## How to exercise it

- Binaries are in `/src/bin`: `traceway` (SQLite), `traceway-duckdb`, `traceway-pgch` (needs PostgreSQL and ClickHouse, not available offline), `traceway-cli`, `traceway-write`.
- Run the SQLite build with `JWT_SECRET=<any 32+ characters> SQLITE_PATH=/tmp/tw.db PORTS=8082 /src/bin/traceway`. It serves the API and the dashboard on port 8082. Register the first user with `POST /api/register`, create a project with `POST /api/projects` (framework `opentelemetry`), and read its token from `GET /api/projects`.
- Seed telemetry with OTLP/HTTP JSON to `/api/otel/v1/*` using `Authorization: Bearer <project token>`.
- Unit tests: `cd backend && go test ./...` (SQLite), `go test -tags telemetry_duckdb ./...`; `cd cli && go test ./...`; `cd frontend && npm test`.
- `AGENTS.md` at the repository root describes every route, its middleware chain and the auth model in detail.

## How we rate severity

- **Critical**: cross-organization or cross-project data access or modification; authentication bypass; account takeover; remote code execution; SQL injection reachable without authentication or with only a project token.
- **High**: stored XSS reachable from ingest (project token) or from another member that executes in the dashboard; privilege escalation within an organization (e.g. `readonly` → write, member → admin); an agent credential escaping its scope or the agent allowlist; authenticated SQL injection; leaking secrets (tokens, password hashes, JWT secret) to someone who should not have them; SSRF from monitors or webhooks to internal addresses on Traceway Cloud.
- **Medium**: information disclosure that stays inside the organization but crosses a role boundary; open redirects in the OAuth flows; CSRF on a state-changing route; a single request that exhausts memory or CPU on the server (ingest must stay bounded).
- **Low**: rate-limit bypasses, user enumeration, missing hardening headers, issues that need a malicious admin of the same organization.

## Anything to leave alone

- Organization owners and admins are trusted within their own organization; what they can do to their own organization's data is not a vulnerability.
- Project tokens are public by design (they ship in client apps). Writing garbage telemetry into the token's own project is expected behaviour, not a finding.
- Self-hosted operators control the environment variables and the host; findings that need control of the server's environment or filesystem are out of scope.
- The deprecated native `/api/report` protocol is still in scope because shipping SDKs use it.
