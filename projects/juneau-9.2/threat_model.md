# Apache Juneau 9.2.x - Threat Model for the Anthropic OSS Scanner

This is the 9.2.x maintenance line (branch `master-9.2`, Java 17). The current development line is enrolled separately; this file covers only what exists on this branch.

## 1. What Juneau is

A Java toolkit with three layers:

1. Marshalling (`juneau-core/juneau-marshall`, `juneau-marshall-rdf`): serializers and parsers that turn POJOs into and out of many wire formats (JSON, JSON5, XML, HTML, UON, URL-encoding, OpenAPI parts, MessagePack, CSV, SOAP, plain text, RDF), driven by reflection-based bean introspection.
2. REST (`juneau-rest/*`): an annotation-driven servlet REST server (`juneau-rest-server`, plus `-rdf` and `-springboot`), a REST client (`juneau-rest-client`), a mock client (`juneau-rest-mock`), and the `juneau-sc-*` server and client.
3. Microservice and config (`juneau-microservice-*`, `juneau-config`): embedded Jetty launcher, a config file API with variable resolution.

Juneau is a library. The in-scope question is whether untrusted input can make the library itself misbehave, independent of how the host application is written.

## 2. Assets to protect

- The host JVM and host: no code execution, no arbitrary file read or write, no server-side request forgery.
- Data returned by REST resources: no guard bypass, no leakage across requests.
- Availability: no unbounded CPU, memory or stack use from a small input.
- Secrets handled by the config API.

## 3. Trust boundaries

Adversarial inputs: request bodies, headers, query, form and path parameters and cookies sent to a REST server; response bodies consumed by the REST client; any document passed to a parser.

Trusted: the application's own classes and annotations, developer-authored configuration files, system properties, the environment and command-line arguments, unless a finding shows they can be reached from an untrusted request without an application bug.

## 4. Attack surface by area

1. Parsers and serializers (highest priority): `json`, `xml`, `html`, `uon`, `urlencoding`, `oapi`, `msgpack`, `csv`, `soap`, `plaintext`, RDF. Look for deep nesting, quadratic or exponential parsing, length-prefix amplification in MessagePack, integer overflow, XML external entity handling on every XML-consuming path (including HTML, SOAP and RDF), and output escaping in serializers.
2. Bean introspection and type resolution: `ClassMeta`, `BeanRegistry`, dictionaries, swaps, `@Bean`. Look for input data that selects a class, constructor or method to invoke, and property-name traversal that reaches unintended getters.
3. REST server (`juneau-rest-server`): guards, matchers, converters, path and content-type handling, built-in pages, swagger output, error pages, static resource serving, header and redirect handling, and the HTML serializer's escaping.
4. Variable resolution and config (`svl`, `juneau-config`): resolution of `$X{...}` variables on untrusted strings, recursion or expansion, and secret leakage through config dumps.
5. REST client: credential forwarding on redirects, TLS verification defaults, header injection.
6. Microservice launcher and `juneau-sc-*`: unauthenticated exposure of endpoints, permissive defaults.

## 5. Severity guidance

- Critical or high: pre-authentication, remote, no unusual configuration, resulting in code execution, arbitrary file access, requests to internal services, guard bypass or sensitive data disclosure under a default or documented-typical configuration.
- Medium: needs a plausible non-default configuration, limited disclosure, or a single small request causing a denial of service.
- Low and informational: hardening gaps, or issues needing a trusted or privileged actor.

## 6. Out of scope

- Third-party dependency flaws, unless Juneau misuses the API in a way that creates the flaw.
- Test directories, `juneau-examples`, `juneau-utest`, `juneau-my-*` sample microservices, `juneau-bct`, and similar test or sample code.
- Build tooling, release scripts and CI workflow files.
- Applications that give untrusted parties control of config files, annotations, system properties or the classpath.
- Denial of service that needs very large inputs where size limits are the host application's job.
- Missing security headers or hardening the host application configures.
- Unsupported Java versions (below 17).

## 7. Report expectations

- One report per distinct root cause, deduplicated by code location.
- A minimal reproducer: a short Java snippet or an HTTP request against a small Juneau REST resource, naming the module and class.
- State the configuration needed and whether it is reachable with default settings.
- Patches should be minimal and in the style of the surrounding code, against `master-9.2`.
