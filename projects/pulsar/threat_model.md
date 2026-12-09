# Pulsar threat model

## What this project does and where untrusted input enters
Apache Pulsar is a distributed publish-subscribe messaging and streaming platform. A deployment is
typically a broker cluster (`pulsar-broker`), a metadata store client, BookKeeper bookies, an optional
proxy (`pulsar-proxy`), and client libraries.

Network-facing components that consume untrusted input:
- the binary protocol ports (default 6650, TLS 6651) and the HTTP/admin/REST/WebSocket ports (default
  8080, TLS 8443); the broker and proxy parse arbitrary frames, headers, metadata and REST payloads from clients;
- authentication and authorization plugins (SASL/JAAS, TLS, tokens, OIDC, Athenz, Kerberos) and the
  admin API;
- multi-tenant namespace/topic names, schema definitions and message payload handling (schema
  deserialization, compression codecs, web-socket proxy framing);
- tiered-storage and connector/IO entry points.

Pulsar's security model is not formally defined (see `SECURITY.md`). It is designed to run behind a
trusted network perimeter, so the listed ports may receive attacker-controlled bytes only from a
client that has legitimately reached them. Authentication and authorization are **disabled by default**
(`authenticationEnabled=false`, `authorizationEnabled=false`); with them off, unauthenticated access is
by design. When they are enabled, treat multi-tenancy as a real boundary: one tenant must not read or
write another tenant's data, nor escalate through the admin API.

## Components that matter most / least
- **Most important:** broker request handling, authentication/authorization, the proxy, schema and
  codec parsing, and anything that crosses a tenant or authentication boundary.
- **Also in scope:** client libraries (they parse server responses), the CLI tools, and the
  BookKeeper/metadata integration glue.
- **Lower priority:** test fixtures, examples, documentation, and the `docker/`, `deployment/` and
  `grafana/` helper assets.

## How to exercise it
- Unit and integration-style tests start a real in-JVM broker. Run a scoped test with
  `./gradlew :<module>:test --tests "<Class>"`; the checkout is at `/src`.
- `bin/pulsar standalone` starts a broker, bookie and metadata store in one JVM.
- Build with `./gradlew assemble`.

## How you rate severity
These levels are guidance, not a formal policy. Judge tenant and auth findings with authentication
and authorization enabled.

- **Critical:** pre-authentication remote code execution, authentication bypass, or cross-tenant
  data read/write when authentication and authorization are enabled.
- **High:** post-authentication RCE, authorization bypass across tenants, or a serious
  confidentiality/integrity break in a network-facing component.
- **Medium:** issues that require an administrator role or a non-default configuration, or that leak
  limited information.
- **Low:** hardening gaps with no demonstrated impact, or issues that need an attacker inside the
  trusted network perimeter.

## By design / out of scope (do not report)
- **Pulsar Functions and connectors execute fully trusted code.** The function instance runtime exists
  to run user-supplied code, and the thread, process and Kubernetes runtimes can read or modify
  anything their environment allows. "A function can run code / modify its environment" is the
  intended behaviour, not a vulnerability. Kubernetes-runtime hardening is a deployment choice, not
  part of the project.
- **Deliberate denial of service by a network-perimeter-trusted client.** Pulsar is designed to sit
  behind a trusted perimeter; rate limiting mitigates unintentional DoS, not a deliberate attack.
- Behaviour that `SECURITY.md` or the user documentation already describes as expected.

## Anything to leave alone
- Do not report the absence of Kubernetes-runtime hardening as a project vulnerability; only the
  hardening hooks the project provides are in scope.
