# Threat model

Publisher's own policy is `SECURITY.md` in the repository, and the full trust boundary is `docs/security-posture.md`.
Where this file and those disagree, they win. Related: docs/authorize.md, docs/authorize-bypass-deployment.md,
docs/discovery-and-access.md, docs/deployment.md, docs/host-integration.md, docs/configuration.md.

## What this project does and where untrusted input enters
- Publisher is a server for the Malloy semantic modeling language. It loads Malloy packages (models, notebooks, static
  HTML data apps under `public/`) from disk, object storage or a git URL, compiles them, and runs queries through
  configured database connections (DuckDB, DuckLake, MotherDuck, BigQuery, Snowflake, Postgres and others). It serves
  a REST API (port 4000), an MCP server (port 4040), the React console, and optionally an admin API.
- Publisher is unauthenticated by design and has no user accounts or tenant model. Every access control
  (`#(authorize)`, `#(access_filter)`, `#(secure)` givens, the discovery and query boundaries) is evaluated against
  what the request carries, and enforces policy only when a trusted tier in front sets the givens.
- Untrusted input: REST and MCP requests (paths, query parameters, bodies, headers), including Malloy query text,
  givens and filter values; the contents of packages being loaded (model source, notebooks, `publisher.json`, zip
  entries, static files); values and names read back from databases; and, in orchestrated mode, manifests and binding
  records pushed by the host.

## Deployment modes, and the attacker each assumes
Rate a finding by the mode it applies to. Severity assumes the mode's documented front-tier duties are met; a finding
that only works when a duty is missing is still worth reporting, rated lower, naming the duty it depends on.

### Local (a developer's machine)
- Started with `npx @malloy-publisher/server` or from a checkout, bound to loopback (`--host 127.0.0.1`), with the
  user's own database credentials. MCP binds `127.0.0.1` unless `PUBLISHER_MCP_HOST` or `PUBLISHER_HOST` widens it.
- Attackers: a package the user did not write (a git URL or a downloaded package), and a web page open in the user's
  browser.
- In scope: code execution, file reads or writes outside the package root, or credential theft caused by loading or
  compiling a package; a package fetch that reaches a link-local or cloud-metadata address; what a web page can do
  through the main listener, which has no Host or Origin check (a known gap); any way past the admin listener's
  checks.

### Standalone, behind a gateway (one team's deployment)
- A gateway or embedding application is the only network path to ports 4000 and 4040. It authenticates the end user,
  sets givens from that identity (at least every `#(secure)` given, replacing client values), strips
  `x-publisher-bypass-authorize`, forwards `x-publisher-caller` and `traceparent`, and blocks for callers of a gated
  package: raw SQL (`sqlQuery`, `sqlSource`, `sqlTemporaryTable`), table stats and MCP `search_database_schema` with
  `tableName`, `/compile` and MCP `compile_model` at `file` or `package` scope, the `includeHiddenFilesAndSources`
  parameter, the operator write routes (or `"frozenConfig": true`), `…/materializations`, the binding-record push and
  `bindingRecord` field, the materialized-table drop, and `/status`.
- Attacker: an authenticated end user whose requests pass that gateway. They can send any query body, Malloy query
  text, filter value, given the gateway does not own, and request to a route the gateway does not block.
- In scope: anything that lets that user read rows, sources, files or credentials the gates and boundaries should deny.

### Orchestrated (a host places packages on several Publisher pods, e.g. on Kubernetes)
- A host (a control plane, router or orchestrator) places packages on Publisher workers, polls `GET /api/v0/status`,
  pushes manifests (`PUT …/versions/{v}/manifest`, `manifestLocation`) and binding records
  (`PUT …/versions/{v}/inputs`), and probes `/health/liveness` and `/health/readiness`. A router in front is the
  gateway above. Publisher cannot tell a host's call from a client's: only the host may reach the host routes.
- Process roles (`PUBLISHER_ROLE`): `serve` (default: REST, MCP, console); `build` (only the host-driven routes in
  `BUILD_ROUTES`, everything else `403 ROLE_NOT_SERVING`, reachable only by the host, but it still runs package SQL);
  `admin` (only the admin API). The admin listener (`PUBLISHER_ADMIN_PORT`, off by default) is unauthenticated, binds
  `127.0.0.1` (`PUBLISHER_ADMIN_HOST`), refuses a non-loopback `Host` not in `PUBLISHER_ADMIN_ALLOWED_HOSTS` and a
  foreign `Origin` or `Sec-Fetch-Site`.
- One worker may hold packages of several environments. Publisher makes no tenant claim for MCP (gap 5 below): the
  documented controls for a shared worker are Malloy restricted mode on caller-supplied Malloy, an egress policy, and
  not exposing MCP to more than one tenant. REST routes are always addressed under one environment.
- Attackers: an end user through the router; a package author (a customer's package is loaded on a shared worker).
- In scope, and serious here: a REST request addressed to one environment that reads another environment's packages,
  connections, credentials, extracts or stored tables; model text reading another package's extracts or stored tables
  on a managed connection; a `build` process answering a route outside `BUILD_ROUTES`; a write accepted under
  `frozenConfig`; a binding record applied with a generation that is not newer; a package load or compile that runs
  code, reads host files or resolves the host's cloud identity against the `PUBLISHER_ALLOW_*_CREDENTIAL_CHAIN` setting.

## The authorize bypass
- Header `x-publisher-bypass-authorize`, compared exactly, untrimmed and in constant time against
  `PUBLISHER_AUTHORIZE_BYPASS_SECRET` (or `PUBLISHER_AUTHORIZE_BYPASS_SECRET_PREVIOUS` during a rotation). With the
  secret unset the header is ignored. A duplicated, comma-joined header cannot match.
- It skips the `#(authorize)` lock and the `#(access_filter)` row filter on `POST …/query` only. `where:` clauses, row
  and byte caps and restricted mode still apply, and a gate declared in caller text is still a 400. Every use
  increments `publisher_authorize_bypass_total` (label `entry_point`) and logs `authorize bypass` at info.
- Honouring the header is documented; the deployment strips it at the edge. In scope: honouring it on a notebook cell,
  `/compile` or any MCP tool, from a body field (`bypassAuthorize` is meant to be inert), with the secret unset, with a
  near-match value, on a later request, or without counting and logging it.

## What Publisher enforces itself (worth attacking)
- Gates fail closed: an undecidable gate denies, a missing or defaulted given fails the request, caller-declared gate
  text is a 400. The query boundary is queryable == discoverable: a source off the package's surface answers 404, worded
  like a missing name.
- Static files: only `public/` is served, `..` is rejected, a symlink out of `public/` is a 403. The compiler reads only
  files inside the package, by realpath, with one fixed message for an escape. Zip entries that are symlinks are
  refused.
- DuckDB lockdown: raw SQL on DuckDB-backed connections must be a single SELECT (DuckDB's parser decides); locked
  instances refuse creating secrets, logging and profiling, attaching catalogs, loading extensions and `SET`; a managed
  DuckLake connection is held to its `main` schema, its `readableSchemas` and its destination schemas.
- Credentials are write-only and omitted from reads; driver errors replace storage URLs with `<storage path>`.
- Package fetch refuses link-local and cloud-metadata addresses on every redirect hop, closes DNS rebinding and always
  verifies TLS. Private address ranges are allowed by design.
- The materialized-table drop checks ownership itself and never drops a table a committed run, loaded binding or
  active run uses. A binding record must carry a newer `generation` (else `409 INPUTS_GENERATION_STALE`).
- `frame-ancestors` is set on every route (`'self'` by default).

## Settings that change the surface (defaults)
`PUBLISHER_HOST` `0.0.0.0`; `PUBLISHER_MCP_HOST` `127.0.0.1` unless `PUBLISHER_HOST` is set; `frozenConfig` `false`;
`PUBLISHER_FRAME_ANCESTORS` `'self'`; `PUBLISHER_MCP_CORS_ORIGINS` none; `PUBLISHER_LOGS_ENABLED` `false`;
`PUBLISHER_MCP_CONFIG_FILE_ENABLED` `true` (writes `.mcp.json` into the working directory, never edits an existing
one); `PUBLISHER_ALLOW_PROXY_CONNECTIONS` `false`; `PUBLISHER_ALLOW_DUCKDB_SETUP_SQL` `false`;
`PUBLISHER_ALLOW_UNVERIFIED_SSH_HOST_KEY` `false`; `PUBLISHER_ALLOW_S3_CREDENTIAL_CHAIN` and
`PUBLISHER_ALLOW_AZURE_CREDENTIAL_CHAIN` `any` (`destinations-only`, `off`); `PUBLISHER_RATE_LIMIT` `0` (REST only).
A setting not holding at its safe value is in scope (for example `setupSQL` running with
`PUBLISHER_ALLOW_DUCKDB_SETUP_SQL=false`). So is what an `ALLOW_*` setting, a widened bind host or a widened frame
policy exposes once turned on: report it, rated by how far it goes beyond what the setting is documented to admit.

## Components that matter most / least
- Most: packages/server/src: the REST and MCP handlers, the gates and the bypass header, package loading and fetching,
  static file serving, the DuckDB lockdown, connection and credential handling, model compile and query execution, the
  host routes, process roles and the admin listener, and the local store (`publisher.db`).
- Less, still in scope: packages/app (the console; XSS there runs on Publisher's origin), packages/cli, packages/sdk.
- Lowest priority, still report: examples/ (sample packages users copy), scripts/, docs/, e2e/, hammer/,
  packages/server/tests, packages/server/k6-tests, and the generated packages/server/src/api.ts and
  packages/sdk/src/client/.

## How to exercise it
- The image is built: the server bundle is packages/server/dist/server.mjs, and the DuckDB extensions are baked under
  ~/.duckdb, so DuckDB-backed packages work offline.
- Serve the bundled examples (DuckDB over local files): `cd /src/packages/server && bun run ./dist/server.mjs --host
  127.0.0.1`. It reads packages/server/publisher.config.json (examples/storefront, governed-analytics,
  html-data-app, clinical-records). REST is on http://127.0.0.1:4000/api/v0, MCP on port 4040. Started with neither
  `--root` nor `--config` from a directory with no publisher.config.json, it falls back to a bundled config whose
  packages are GitHub URLs, which fails offline.
- Other modes: `PUBLISHER_ROLE=build` or `admin`; `PUBLISHER_ADMIN_PORT=4100` for the admin listener;
  `PUBLISHER_AUTHORIZE_BYPASS_SECRET=<value>` to exercise the bypass; `PUBLISHER_FROZEN_CONFIG=true`.
- Tests: `cd /src/packages/server && bun run test:unit` (src/**/*.spec.ts) and `bun run test:component`
  (tests/component, tests/conformance) run offline. `test:integration` needs external databases.

## How you rate severity
- Critical: remote code execution in the server process through a request, a package load or a model compile;
  connection credentials, secrets or the host's cloud identity returned to a caller or usable by a package against the
  credential-chain settings; in orchestrated mode, a REST caller of one environment reading another environment's data
  or credentials.
- High: a caller behind the documented gateway crossing a boundary Publisher claims: an `#(access_filter)` or
  `#(authorize)` gate granting what its expression denies for the givens sent (including none), querying a source the
  package never exported, SQL injection through a query parameter, given or filter value that escapes the compiled
  query, escaping the DuckDB lockdown (a second statement, creating a secret, attaching a catalog, loading an
  extension), reading files outside the package or `public/` root, a package fetch reaching a link-local or metadata
  address, the bypass header honoured where it must not be or without being counted and logged, a `build` process or a
  `frozenConfig` server accepting what it must refuse, the admin listener's Host and Origin checks defeated from a
  browser.
- Medium: an unauthenticated request that crashes the server or exhausts its memory; stored or reflected XSS in the
  console or a data app under the default `'self'` frame policy; schema, table or column names leaking past the
  discovery boundary; secrets written to a log line or error that only operators read.
- Low: denial of service that needs a crafted package; issues that only weaken defense in depth behind the trusted
  tier.
- A finding in a bundled dependency is rated by what it lets an attacker do through Publisher, not by its CVSS score.

## Anything to leave alone
Nothing. Report everything you find, including the documented behaviour and known gaps below. For each of these, say
that `SECURITY.md` or docs/security-posture.md documents it, show what it lets an attacker do in each deployment mode,
and rate it by that impact. A new way to exploit a known gap, or a gap wider than the docs say, is a finding in its own
right.

Documented as working as intended in `SECURITY.md`, or listed as known gaps in docs/security-posture.md:
- The REST and MCP surfaces being unauthenticated; REST binding `0.0.0.0` by default; the main listener having no Host
  or Origin check, and still serving the deprecated `POST /watch-mode/start` and `/stop`.
- Givens, `#(access_filter)` and row-level access being caller-asserted; gates not following author joins (the
  `join-bypass` warning is the check); an `#(access_filter)`-only source acting as a schema oracle; an older package
  version keeping its own gates.
- The bypass header being honoured with the right secret, and having no off switch.
- Broad reach for whoever can publish a package, write a model or `PATCH` a connection; raw SQL routes skipping every
  gate; `/compile` at `file` or `package` scope revealing hidden sources; stored tables holding every caller's rows.
  These are the routes the gateway blocks.
- Package `public/` JavaScript running same-origin with no `script-src` CSP; `embed_token` and `setToken`
  authenticating nothing; resize `postMessage` handlers not checking `event.origin`.
- MCP having no tenant scoping (`list_packages` and `search_database_schema` enumerate every loaded environment without
  `environmentName`); the Postgres and SQL Server session pool being shared by every environment on a worker.
- The logs store, when `PUBLISHER_LOGS_ENABLED=true`, being readable by anyone who reaches the server.
- A package's own `publisher.json` naming a non-https `manifestLocation`, read with the server's identity (planned for
  removal).
- The materialized-table drop's in-use check seeing only this server, and its 404 versus 409 answer revealing whether a
  relation exists.
- A deployment that widened `PUBLISHER_FRAME_ANCESTORS`, `PUBLISHER_MCP_HOST` or an `ALLOW_*` setting, and anything
  that only works by ignoring the front-tier duties above.
