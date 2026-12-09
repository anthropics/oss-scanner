# Threat model: Apache Camel

The authoritative model is Camel's Security Model page, kept in the repository at
`docs/user-manual/modules/ROOT/pages/security-model.adoc` and published at
https://camel.apache.org/manual/security-model.html. It is the reference the
Camel PMC uses to triage reports. This file restates it for the scanner; where
the two differ, the page wins. The page carries the full in-scope class list,
the per-class advisories and the triage dispositions, and it is worth reading in
full before reporting.

## What this project does and where untrusted input enters

Camel is an integration framework that is embedded in someone else's
application. It is not a standalone server or a multi-tenant managed service. A
route author wires components together with a DSL (Java, YAML, XML and others); a
consumer reads messages from a transport and the engine moves each `Exchange`
through the route.

The adversary the framework defends against is an external message sender: a
network or filesystem peer who places a message on a transport a Camel consumer
reads from. That attacker controls the body, headers, attachments and transport
metadata of the message, and may replay or shape it within the protocol's
limits, against the framework's own machinery (expression languages, type
converters, the `Exchange` / `Message` model, the header namespace, the EIP
processors, property-placeholder and bean-reference resolution, and any default
parser a consumer or data format uses).

Three further inputs count as attacker-controlled even though they do not arrive
as a message on the transport, because each reaches Camel from a service the
operator configured and is easy to mistake for trusted data:

- Names and metadata a remote backing service reports back: object, blob and
  bucket names, remote file names and directory listings, the redirect an HTTP
  server answers with. Whoever can write to that store or run that server, not
  only the peers who can reach the route, chooses these.
- The output of a large language model in the AI components, including the field
  names and arguments of a tool call. Model output is untrusted input, not a
  trusted control channel.
- Transport metadata that is not a message header: query parameters, path
  segments, subscription and topic names, connection attributes, which reach the
  `Exchange` through the same mapping code as headers.

A second, weaker adversary is other local accounts on the same host: they cannot
act as the service account, but Camel must not widen what they can read by
writing secrets, keys or message content to world-readable files.

Not in the adversary model (a report that needs one of these as the attacker is
out of scope): route authors (route code is trusted code), deployment operators
(misconfiguration is theirs unless a framework default exposed it), peers
reaching a management surface, and the authors of transitive third-party
dependencies.

## Components that matter most / least

In scope are the artifacts released from the `apache/camel` repository:
`camel-core`, the 350+ components, the DSLs and the Camel CLI. A report is in
scope when it shows that the framework, in a default or reasonably-expected
configuration, lets untrusted input cross a trust boundary the model says it
should not. A pattern the project's own documentation shows is, by definition,
reasonably-expected.

Out of scope here are the sibling subprojects, which ship on their own release
trains and are triaged against their own scope even though the same PMC handles
them on the same private list: Camel K, Camel Quarkus, Camel Spring Boot, Camel
Kafka Connector and Camel Karaf. They inherit this trust model for the core
routing they embed, but each adds its own deployment surface that this model does
not describe.

A candidate in a `core/camel-*` module is judged first against the core
router-engine invariants on the page: the engine does not, by its own action,
evaluate `Exchange` content as an expression, select a dispatch target from
untrusted content, deserialise attacker-chosen types during automatic
conversion, resolve property placeholders or `#class:` / `#bean:` references from
message content, or promote wire input into the internal `Camel*` header
namespace. If the engine upheld every invariant and the problem exists only
because a route author authored an expression or wired an untrusted source
straight through, that is route-author territory, not a framework bug.

## How to exercise it

- Camel is a multi-module Maven build. The image this Dockerfile produces has
  every module compiled and installed in its local Maven repository and has no
  network.
- Unit tests live under each module's `src/test`. Build and run one module
  offline from its installed siblings, for example
  `./mvnw -o -pl core/camel-core test` or
  `./mvnw -o -pl components/camel-<name> test`.
- Many components' tests are integration tests that need Testcontainers, a
  broker, an app server or a cloud endpoint. Those are not available in the scan.
  A reproducer is most convincing as a focused unit test on the affected module.

## How you rate severity

Each property the framework upholds maps to an indicative tier. The tiers are
indicative: they are the range the PMC has published since 2015 for these
artifacts, and the PMC assigns the definitive CVSS vector per report from the
attack vector, the configuration needed to reach the code path, and the concrete
impact shown.

- Medium to High is the usual range for a framework finding: untrusted data
  turned into executed code, an OS command, an unrequested expression evaluation
  or a bean / method / endpoint dispatch; unsafe deserialisation; XML / XSLT /
  XSD / XPath parsing that resolves external or remote resources (XXE, SSRF); an
  attacker choosing the host Camel connects to or the file it reads, or a
  redirect carrying the endpoint's credentials to a server-chosen host; a file,
  mail, FTP or object-store path escaping the configured root via `../` or an
  absolute path, including a name the remote store reported back; an
  authentication or authorization component that does not actually enforce; or
  one exchange's body, key, token or thread-bound authentication reaching
  another.
- Medium for an integrity or signature check that fails open, and for untrusted
  input spliced into a back-end query language Camel itself builds.
- Low to Medium for disclosure of secrets or internal `Exchange` state, judged
  against the default production log levels (INFO, WARN, ERROR), not DEBUG or
  TRACE.
- Critical is reserved for a finding that reaches code execution or full
  compromise with no precondition at all.
- Denial of service through resource exhaustion carries no framework guarantee
  and is out of scope: the operator bounds it with `throttle`, `circuitBreaker`,
  resilience4j and JVM limits. A defect that stops a limit Camel does offer (for
  example `maxDecompressedSize` on the Zip and Tar data formats) from enforcing
  its documented value is fixed as hardening, not published as a CVE.

The one class that is always in scope regardless of tier: any of the above
reachable simply by adding the component to a route and sending a message, with
no risky option set.

## Anything to leave alone

These are the recurring claims that are not framework vulnerabilities under this
model. The Security Model page lists more, with the section that discharges each.

- "Component X depends on a JAR with CVE-Z." Transitive dependency: the report
  belongs upstream. Camel may bump the dependency, but the CVE is closed against
  the upstream project. A scanner's "uses a class that has historically had CVEs"
  is not a finding without a demonstrated, reachable trust-boundary breach.
- "`simple(...)`, `xpath(...)`, `groovy(...)`, `jexl(...)` or `mvel(...)`
  evaluates untrusted input." The expression text is route-author code. In scope
  only when the framework itself passes `Exchange` content to an evaluator with
  no route-author expression placed there.
- "`.bean(...)`, `.process(...)`, `Runtime.exec(...)` or a `Class` reference
  allows RCE." Route-author primitives by design; route code is trusted.
- "A `Camel*` header controls dispatch, so the consumer is vulnerable."
  Bean-based dispatch through internal headers is the public contract. In scope
  only when an inbound mapping site (a consumer, a data format, a structured
  content mode, a document-parsing producer or a transport binding) promotes an
  untrusted-origin value into that namespace without an effective inbound
  `HeaderFilterStrategy` (the CVE-2025-27636 family).
- "Application-level header X (`To`, `Subject`, an HTTP `X-...`, a JMS property,
  an AMQP / MQTT / Kafka header) is not stripped." These are each component's
  documented header contract and are intentionally passed through; the framework
  filters only the internal `Camel*` namespace. The route author sanitises at the
  trust boundary. (Check first what the header does: if it selects a target, an
  operation, the context an exchange joins, or the transport and its credentials,
  it is a control header and it is in scope however it is spelled.)
- "`DefaultHeaderFilterStrategy` can be bypassed by changing case (`caMEL`)." It
  is case-insensitive out of the box.
- "The developer console, the backlog debugger, the `Tracer` / `BacklogTracer`,
  JMX, Jolokia or `camel-management` exposes operations that execute code or read
  `Exchange` state." These are management surfaces; the trust boundary is the
  surface itself (JMX authentication, the Jolokia restrictor, the network
  exposure of the management port), not the individual MBean method. The same
  framing covers the Camel TUI `--mcp` and `--web` servers, which bind to
  loopback, and its AI panel running tools without asking.
- "A finding manifests only under `camel.main.profile=dev` or `=test`." No
  profile is applied by default; `dev` is deliberately less guarded. Production
  runs `prod`, which is the reference posture.
- "`camel-FOO` logs a body, header or configuration value at DEBUG or TRACE."
  Diagnostic levels are enabled by the operator and are expected to reveal
  internal detail. Information-disclosure findings are judged at the default
  production levels.
- "`camel-FOO` uses MD5 / SHA-1 / a non-cryptographic hash." Camel uses content
  hashing for idempotency keys, content-based routing identifiers, partitioner
  selection and cache keys. A finding needs the use to be a security primitive
  (authentication, integrity, secret derivation, signature), not a routing or
  identification one.
- "Option `allowJavaSerializedObject=true`, `transferException=true`,
  `mapJmsMessage=true`, `trustAllCertificates=true` or
  `hostnameVerificationEnabled=false` enables unsafe behaviour." Documented
  opt-ins; the operator accepted the consequence.
- "A deprecated component still ships and has a CVE." Deprecated components are in
  limited scope; the primary remedy is the documented migration. A component
  removed from all supported releases is out of scope.

Three inverse errors worth keeping in mind, because each has produced an accepted
advisory and is not a non-finding:

- A component that declares a `HeaderFilterStrategy` is not thereby safe: a
  strategy that is constructed and overwritten, or consulted on one entry point
  but not a sibling, filters nothing on the path that matters
  (CVE-2026-78329, CVE-2026-85314). A filter that is never consulted is not a
  filter.
- A message reaching a control endpoint such as `dynamic-router-control:` is
  `Exchange` content, not a management surface, and is judged like any other
  endpoint (CVE-2026-83531).
- A finding that needs Saxon-HE or another third-party implementation on the
  class path is not dismissed when another Camel component is what puts it there
  (CVE-2026-91858).
