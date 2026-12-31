# Threat model: Apache Druid

Druid's own trust model is documented in `docs/operations/security-overview.md` ("Druid security trust model")
and `docs/operations/security-user-auth.md`. Read those first; this file summarizes them for the scanner.

## What this project does and where untrusted input enters
- Druid is a distributed real-time analytics database. Processes: Broker and Router (query entry points),
  Coordinator and Overlord (control plane), Historical, Indexer/MiddleManager/Peon (data serving and ingestion).
- The attacker we care about is a **network client of the HTTP APIs** who is either unauthenticated, or
  authenticated with **only `DATASOURCE READ` permissions** on some datasources. "Read-only user" below means
  this user. Their inputs:
  - SQL (`/druid/v2/sql`, Avatica JDBC at `/druid/v2/sql/avatica/`) and native JSON queries (`/druid/v2`).
  - HTTP headers, cookies and credentials processed by authenticators (basic, LDAP, Kerberos, pac4j/OIDC, JWT).
  - The web console (`web-console/`, served by the Router), e.g. XSS that runs in an admin's browser.
- Data being ingested (Kafka/Kinesis records, files in Avro, Parquet, ORC, Protobuf, JSON, CSV) is untrusted
  content, but the ingestion *spec* that points at it is written by a trusted user (see below).

## Trust boundaries (from the documented model)
- Users with `DATASOURCE WRITE`, `STATE READ/WRITE` or `CONFIG READ/WRITE` are trusted and can act as the
  Druid process. Submitting an ingestion task or supervisor, choosing input source URLs, or reading local files
  through them is expected behavior, not a vulnerability.
- Druid assumes an isolated, protected cluster network. Traffic between Druid processes, and the metadata
  store, ZooKeeper and deep storage, are trusted. Attacks that require controlling another cluster node or these
  services are out of scope.
- JavaScript functionality is disabled by default and documented as unsafe for untrusted users
  (`docs/development/javascript.md`). Issues that need `druid.javascript.enabled=true` are out of scope.
- The default `allowAll` authorizer grants everything by design, and the `readOnly` authorizer in
  `druid-basic-security` grants READ on every resource type by design. Findings must assume authentication and a
  per-user authorizer (for example the basic authorizer) are configured. Pointing the anonymous authenticator at
  `allowAll` or `readOnly` is a deployment choice, not a vulnerability.
- A user with `DATASOURCE READ` on a datasource can list that datasource's tasks and see their status and MSQ task
  reports, including other users' tasks. That is by design.
- Authenticators form a chain. A missing, invalid or malformed credential that passes to the next authenticator
  (for example `anonymous`) is not a bypass when it ends with no more access than sending no credential at all.

## Components that matter most / least
- Most: authentication and authorization enforcement (`server/.../server/security/`,
  `extensions-core/druid-basic-security`, `druid-kerberos`, `druid-pac4j`), datasource and row/column-level
  access checks on the SQL and native query paths (`sql/`, `server/`, `processing/`), the Router proxy, and
  anything that lets a read-only user read datasources they lack permission for, see secrets
  (`SensitiveProperties`, dynamic config providers), or reach files or the network on the server's behalf.
- Less: ingestion input-format parsers. A crafted record that only fails its own ingestion task is a robustness
  bug, not a vulnerability. It is in scope only when it crashes or exhausts a process shared with other tasks or
  queries, or discloses data.
- Out of scope: `extensions-contrib/` (community-maintained), `benchmarks/`, `embedded-tests/`, `examples/`,
  `website/`, test code, and distribution/packaging scripts.

## How to exercise it
- The image has every default module compiled and installed, and Maven runs offline. Run unit tests per module
  with Druid's `skip-static-checks` profile, for example
  `./mvnw -pl server test -P skip-static-checks -Dtest=AuthorizationUtilsTest`. Without that profile Maven also
  runs checkstyle, PMD, forbiddenapis and animal-sniffer, which the image never ran and which may need downloads.
  `embedded-tests` need Docker and will not run.
- SQL planning tests live under `sql/src/test` (`BaseCalciteQueryTest` subclasses) and are a convenient way to
  run a query end-to-end against in-memory segments, including with authorization (`CalciteTests` auth fixtures).

## How you rate severity
- Critical: unauthenticated remote code execution, or authentication bypass that yields admin/WRITE access.
- High: an authenticated read-only user gaining code execution, WRITE/STATE/CONFIG capability, or reading
  datasources/columns/rows they are not authorized for; disclosure of credentials or secrets to such a user.
- Medium: SSRF or local file read reachable by a read-only user; stored XSS in the web console; denial of service
  of a process by a single request from a read-only or unauthenticated user.
- Low: information leaks of non-sensitive metadata (versions, internal hostnames), reflected issues that require
  unusual configuration.
- Anything reachable only by a trusted user as defined above is not a vulnerability.

## Anything to leave alone
- Resource exhaustion from expensive but legitimate queries (large scans, high-cardinality group-bys) that query
  limits, timeouts and laning are meant to manage.
- Known-vulnerable transitive dependencies without a demonstrated reachable path in Druid code; these are tracked
  through `owasp-dependency-check-suppressions.xml` and dependabot.
- Attacks that need a server-side secret (for example the pac4j cookie passphrase), or a deserialization gadget
  class that is not on Druid's default classpath. Hardening advice that shows no gain for an attacker is not a
  finding.
- Things that are not Druid code: credentials in the website, docs, git history, old test configs or forks; the
  Docker images and CVEs in their base image; GitHub and CI content.
- JDBC URLs other than PostgreSQL, MySQL and MariaDB in JDBC lookups or the SQL input source. The JDBC property
  allow-list (`druid.access.jdbc.*`) only covers those, and operators reject other URLs with
  `druid.access.jdbc.allowUnknownJdbcUrlFormat=false`.
