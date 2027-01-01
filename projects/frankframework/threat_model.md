# Threat model: Frank!Framework

This is a proposed scanner-oriented model for
[frankframework/frankframework](https://github.com/frankframework/frankframework),
based on its `master` branch . It is not an official security
policy; maintainers should review the assumptions and severity guidance. The
project's [security policy](https://github.com/frankframework/frankframework/blob/master/SECURITY.md)
takes precedence.

## What this project does and where untrusted input enters

Frank!Framework is a Java integration framework for exchanging, modifying and
aggregating messages between systems. Operators deploy Frank!Applications with
XML configurations containing adapters, receivers, pipelines and senders. It
can run as a Spring Boot application or in an application server. The console
and management APIs provide operational access.

Treat message data as untrusted even when a connection is authenticated:
external senders, compromised peers or less-privileged users may control message
bodies, headers, URL paths and query parameters, attachments, filenames, and
protocol metadata. Depending on the configured adapters, data can arrive over
HTTP/SOAP, messaging systems, files, databases and other integrations. Responses
and metadata from external services and stores are also untrusted. One message
or request must not gain access to another's data or credentials.

Configuration authors and deployment administrators are trusted to choose
adapters, credentials, scripts, destinations and application security settings.
Configuration is powerful and is not a sandbox for untrusted authors. This does
not excuse a framework defect that lets message data alter trusted configuration
or control behavior beyond what the configuration intentionally permits.

The management console and APIs are privileged surfaces, but their authentication
and authorization boundaries still matter: an unauthenticated or lower-privileged
user must not obtain operations or data reserved for a higher role. Assess
exposure using the actual deployment and documented settings, not an assumption
that every endpoint is public or protected by default. Application owners also
control the security of their Java runtime, application server, network,
dependencies and application-specific configuration.

Assets include message contents and integrity, credentials and keys, stored
data, access to connected systems, service availability, and administrative
control. Examine whether input crosses a boundary to execute code or expressions,
read or write files, make network requests, run database queries, access another
user's data, or invoke privileged management operations.

## Components that matter most / least

- Prioritize `core/` message processing, receivers, senders, HTTP/SOAP, XML and
  other parsers, transformations, database access, file handling, credential
  handling, and any code that maps external input to control information.
- Prioritize `security/`, `management-gateway/`, `console/`, `webapp/` and
  management endpoints in `core/`: check authentication, authorization,
  session handling and exposure of sensitive operational data.
- Integration modules such as `messaging/`, `filesystem/`, `dbms/`, `aws/`,
  `batch/` and `mcp/` are in scope where shipped code processes untrusted data
  or mediates access to external systems. Consider the actual module and
  configuration required to reach a finding.
- `ladybug/`, `larva/` and example or test applications have different
  intended deployment contexts. The security policy says Ladybug and Larva
  are disabled by default on ACC/PRD, IAF_Util should not be used outside
  development, and (Log) FileViewer permissions are limited to the log
  directory by default. A bypass of an enforced boundary or an unsafe default
  can still be relevant; state the required settings and environment.
- Test fixtures, development-only tooling, third-party services and
  application-specific configurations are lower priority than shipped
  production paths. Report an issue in framework code when it creates a
  reachable vulnerability, even if a third-party dependency is involved;
  identify the affected upstream component where applicable.

## How to exercise it

- Use the repository's [README](https://github.com/frankframework/frankframework/blob/master/README.md)
  and [contribution guide](https://github.com/frankframework/frankframework/blob/master/CONTRIBUTING.md)
  for current Java, Maven, frontend and application-server requirements.
  The repository is a multi-module Maven project with a Maven wrapper (`mvnw`).
- Module tests are under paths such as `core/src/test/` and
  `security/src/test/`. Prefer a focused test demonstrating the source of
  untrusted input, the configuration and the security impact.
- `example/` contains an example application. `test/` contains the IAF-Test
  application and Larva scenarios. Follow
  [TESTING_WITH_IAF-TEST.md](https://github.com/frankframework/frankframework/blob/master/TESTING_WITH_IAF-TEST.md)
  to run the application and scenarios; some integration tests require a
  server, broker, database, drivers or other dependencies.
- Use an isolated local environment and dummy credentials and services. For
  every finding, record the framework revision, configuration, deployment
  stage, authentication and role prerequisites, input, and observable impact.

## How you rate severity

These are proposed guidelines, not official ratings. Assess actual
exploitability, privileges, interaction, configuration, exposure and impact;
the maintainers determine the final severity and applicable CVSS score.

- **Critical:** Credible unauthenticated remote code execution or comparably
  complete compromise through a normally exposed production path with minimal
  prerequisites.
- **High:** Code execution, substantial unauthorized access or modification,
  credential disclosure, authentication/authorization bypass, or serious
  cross-request data exposure across a meaningful trust boundary; lower the
  rating when strong prerequisites materially limit exploitation.
- **Medium:** More limited unauthorized access or disclosure, request
  forgery, injection, integrity loss or denial of service with a reproducible
  security impact. Resource exhaustion depends on the work required, impact,
  existing limits and deployment, rather than being automatically assigned a
  fixed severity.
- **Low:** Limited information exposure or defense-in-depth weaknesses with
  minor demonstrated impact. Do not treat a speculative sink, dependency
  version or unsafe-looking API call alone as proof of a vulnerability.

## Anything to leave alone

- Do not report intentional capabilities of a trusted configuration author,
  such as defining a script, a destination or a file operation, as privilege
  escalation solely because the capability is powerful. Investigate when an
  attacker can influence those choices across a trust boundary.
- Do not assume that application-specific validation, authentication or
  endpoint exposure is provided by the framework when the application or
  hosting stack is responsible. Conversely, do not dismiss a framework bypass
  or an unsafe framework default as merely application misconfiguration.
- Do not report a development or diagnostic feature merely because it can
  access sensitive data when deliberately enabled for an authorized operator.
  Report unintended exposure, access-control bypasses and production-relevant
  unsafe defaults with their prerequisites.
- Avoid duplicate reports and unsupported claims based only on a dependency
  advisory, generic best practices or untrusted data reaching a parser. Show a
  reachable affected path and concrete impact, including any required opt-ins.
- Do not publish vulnerability details in public issues. Follow the
  [security policy](https://github.com/frankframework/frankframework/blob/master/SECURITY.md):
  email security@frankframework.org with `SECURITY` in the subject and include
  reproduction steps and relevant versions.