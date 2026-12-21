# Apache Juneau - Threat Model for the Anthropic OSS Scanner

Status: DRAFT for PMC review. Based on the module layout of `apache/juneau` (master, 10.1.0-SNAPSHOT, Java 17). Format is free-form per the scanner docs; place at `.oss-scanner/threat_model.md` or beside `project.yaml`.

## 1. What Juneau is

A Java toolkit with three layers that matter for security:

1. Marshalling (`juneau-core/juneau-marshall`): serializers and parsers that turn POJOs into, and out of, many wire formats, driven by reflection-based bean introspection.
2. REST (`juneau-rest/*`): annotation-driven REST server (`juneau-rest-server`, servlet based), REST clients (several transport providers), auth modules (JWT, OAuth, OIDC RP, SAML), and MCP (Model Context Protocol) server/client modules.
3. Microservice and tooling (`juneau-microservice/*`, `juneau-sc`, `juneau-terminal*`, `juneau-console*`): embedded Jetty or Tomcat launchers, a config file API with variable resolution, a console and terminal UI.

Juneau is a library. Most real-world risk is in what a downstream application does with it, so the in-scope question is always: can attacker-controlled input make the library itself misbehave, independent of how the host application is written?

## 2. Assets to protect

- Confidentiality and integrity of the host JVM and its host (no code execution, no arbitrary file read/write, no SSRF).
- Data returned by REST resources (no auth bypass, no data leaked across requests, no sensitive config echoed).
- Availability of the host process (no unbounded CPU, memory, stack or thread consumption from a small input).
- Secrets handled by the config API and auth modules (keys, tokens, passwords).

## 3. Trust boundaries and adversarial inputs

Adversarial (treat as attacker-controlled):

- Request bodies and parts sent to a Juneau REST server, in any supported content type, plus headers, query/form/path parameters, and cookies.
- Response bodies from remote servers consumed by the REST clients and the MCP client.
- Any document handed to a parser: JSON, JSON5, JSONL, XML, HTML, UON, URL-encoding, OpenAPI-style parts (`oapi`), MessagePack, CBOR, BSON, Protobuf, CSV, YAML, TOML, HOCON, HJSON, INI, Parquet, RDF (`juneau-marshall-rdf`), SOAP, SSE, Markdown, plain text.
- Tokens and assertions in the auth modules: JWT (`juneau-rest-server-auth-jwt`), OAuth and OIDC (`-auth-oauth`, `-auth-oidc-rp`, `juneau-rest-auth-oauth-flow`), SAML XML (`-auth-saml`).
- Inbound MCP JSON-RPC traffic (`juneau-rest-server-mcp*`, `juneau-bean-jsonrpc`, `juneau-bean-mcp-*`).
- Console and terminal inputs exposed over HTTP/WebSocket (`juneau-console*`, `juneau-terminal-*`).

Trusted (not adversarial): the application's own classes and annotations, the developer-authored configuration files, system properties, the process environment, and command line arguments, unless a finding shows these can be reached from an untrusted request without an application bug.

## 4. Attack surface by area

### 4.1 Parsers and serializers (highest priority)
`org.apache.juneau.marshall.*`: `json`, `json5`, `jsonl`, `xml`, `html`, `uon`, `urlencoding`, `oapi`, `msgpack`, `cbor`, `bson`, `protobuf`, `prototext`, `csv`, `yaml`, `toml`, `hocon`, `hjson`, `ini`, `parquet`, `soap`, `sse`, `markdown`, `plaintext`.
Look for: stack overflow or unbounded recursion on deeply nested input, quadratic or exponential parsing, memory amplification from length prefixes in binary formats, integer overflow in size handling, XXE or entity expansion in the XML-based parsers (XML parsing goes through a secure input-factory wrapper; verify it holds for every XML-consuming path including HTML, SOAP, RDF and SAML), output injection in the serializers (XML/HTML/JSON escaping, header and URL injection, CSV formula injection).

### 4.2 Bean introspection, type resolution and reflection
`ClassMeta`, `BeanRegistry`, bean dictionaries, `Swap`s, `@Bean`/`@Marshalled` machinery, and type-name resolution (for example a `_type` discriminator in the data).
Look for: any path where input data selects a Java class, constructor, or method to invoke (polymorphic deserialization gadgets), instantiation of arbitrary classes by name, initialization side effects from class loading, setter/constructor invocation with attacker-chosen arguments, and property-name traversal that reaches unintended getters. Juneau does not use Java native serialization for its formats; flag any use of `ObjectInputStream` reachable from untrusted data.

### 4.3 REST server
`juneau-rest-server` (`RestContext`, `RestOpContext`, request/response processing, guards, matchers, converters, `ops` such as swagger/admin endpoints, `management` such as logging and dumps, `health`, `metrics`) plus view modules (FreeMarker, JSP, Mustache, Thymeleaf) and `juneau-rest-server-springboot`.
Look for: authorization or guard bypass, path and URL-pattern confusion, content negotiation or method-override tricks, request smuggling-adjacent header handling, CSRF/origin checks, reflected or stored XSS in the HTML serializer and built-in pages, template injection in the view modules, information disclosure through error pages, swagger/OpenAPI output or admin/management/dump endpoints, path traversal in static file or resource serving, and CRLF injection in response headers or redirects.

### 4.4 Variable resolution and the config API
`juneau-commons/.../svl` (Simple Variable Language: `$X{...}` variables and an internal expression evaluator, `ExprEvaluator`/`ExprParser`) and `juneau-core/juneau-config` (including `ConfigVar`). Variables include system properties, environment, args, manifest, dotenv and env-file readers (`org.apache.juneau.commons.svl.vars`). Juneau does not embed Spring SpEL; its expression evaluator is its own code.
Look for: resolution of variable syntax on attacker-controlled strings (for example request values being fed to a resolver that can read environment variables, system properties or files), unintended method invocation through the expression evaluator, recursion or expansion bombs, and secret leakage through config dumps.

### 4.5 REST clients and SSRF
`juneau-rest-client*`, `juneau-ng-rest-client-*` (Apache HttpClient 4.5/5, Java HttpClient, Jetty, OkHttp transports); the repo contains an SSRF-guard connection manager and a redirect credential guard.
Look for: credential forwarding on cross-origin redirects, SSRF guard bypass (DNS rebinding, IPv6 and encoded-IP forms, redirects), TLS verification disabled by default, and header injection.

### 4.6 Auth modules
JWT signature and algorithm handling (`alg: none`, algorithm confusion, key selection), OAuth and OIDC relying-party flow (state/nonce/PKCE, redirect URI validation), SAML (signature wrapping, XXE, replay, audience/recipient checks). Cryptographic code is mostly delegated to libraries; scope is the Juneau glue code.

### 4.7 MCP server and client
Tool, prompt and resource dispatch driven by JSON-RPC from an untrusted peer. Look for: calling operations the application did not expose, schema or argument validation gaps (see `McpSchemaSafety`), session handling and cross-session leakage, SSE stream abuse, and OAuth 2.1 token handling in the client.

### 4.8 Microservice, console and terminal
`juneau-microservice-*` (Jetty and Tomcat launchers, `Microservice`, logging, `TraceContext`), `juneau-console*` and `juneau-terminal-*` (a terminal region can start a process). Look for: unauthenticated exposure of console or terminal endpoints, command execution reachable from a web request, default credentials or permissive defaults, and WebSocket origin checks.

## 5. Likely vulnerability classes (rough priority)

1. Remote code execution through deserialization or reflection gadgets.
2. XXE, SSRF, and path traversal.
3. Authentication or authorization bypass in REST guards and auth modules.
4. Denial of service from small inputs (recursion, amplification, regex backtracking).
5. Injection and XSS in serializers, HTML output and view modules.
6. Information disclosure (config values, stack traces, management endpoints).
7. Memory-safety-like logic errors in binary format parsers (bounds, overflow).

## 6. Severity guidance

- Critical or high: pre-authentication, remote, no unusual configuration, and results in code execution, arbitrary file access, SSRF to internal services, auth bypass, or sensitive data disclosure through default or documented-typical configuration.
- Medium: needs a non-default but plausible configuration, or gives a limited disclosure, or a DoS that a single small request triggers.
- Low and informational: hardening gaps, issues requiring a trusted or privileged actor.

## 7. Out of scope

- Vulnerabilities in third-party dependencies (Jetty, Tomcat, Jackson-like libraries, OpenSAML, Apache HttpClient, FreeMarker and others). Report only if Juneau misuses the API in a way that creates the flaw.
- Everything under test directories, `juneau-examples`, `juneau-petstore`, `juneau-integration-tests`, `juneau-microservice-examples`, `juneau-my-*` sample microservices, `juneau-test-*` and `juneau-bct` (test and assertion utilities), unless a flaw is copied into a shipped artifact.
- Build tooling, release scripts (`juneau-release*.sh`), and CI workflow files.
- Applications that deliberately give attackers trusted-level control: untrusted authors of config files, annotations, system properties, or classpath contents.
- DoS requiring large (multi-megabyte or larger) inputs where size limits are the host application's job.
- Missing security headers or hardening that the host application configures.
- Findings that only apply to unsupported Java versions (below 17) or to the `-SNAPSHOT` build tooling.

## 8. Report expectations

- One report per distinct root cause (deduplicate by the vulnerable code location, not by input variant).
- Include a minimal reproducer: a short Java snippet or an HTTP request against a small Juneau REST resource, with the exact module and class.
- Proposed patches should be minimal and in the style of the surrounding code; the PMC handles merging and release.
- State which module and which configuration the issue needs, and whether it is reachable with default settings.
