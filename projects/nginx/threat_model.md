# nginx threat model

Official published reference: https://nginx.org/en/security_threat_model.html
(v1.8, 2026-12-24). The complete official threat model is included below for
offline scanning, followed by OSS Scanner scope, severity, and build notes.

## Terms

- **Trusted input**: input nginx is not expected to treat as potentially
  malicious.
- **Untrusted input**: input nginx is expected to treat as potentially
  malicious.
- **Loaded code**: code deployed by the operator for execution in nginx,
  such as a native module from outside the nginx repository (statically
  linked or dynamically loaded), a JavaScript or Lua script, or a
  WebAssembly module.
- **Configuration inputs**: `nginx.conf`, included configuration,
  certificates and keys, and operator-provided data files read by modules
  as part of configuration at startup or reload, such as GeoIP databases.

## Scope

This model covers the code in the nginx repository as built for
production use of a supported version, whether or not a module is enabled
in a particular package.

Not covered:

- Windows builds.
- Modules documented as experimental (except `ngx_http_v3_module`; see
  [Scanner scope note: HTTP/3 and QUIC](#scanner-scope-note-http3-and-quic)
  below).
- [Upstream responses](#input-sources) resulting only in availability
  impact.
- Documented behavior and stated limitations.
- Undocumented directives, and directive values outside the documented
  range.
- Contrived or synthetic configurations not representative of production
  deployments.
- Configurations that [cross a trust boundary](#misconfigurations).
- Bugs in [loaded code](#loaded-code) or third-party libraries. Incorrect
  use of these libraries by nginx is covered.

Requiring a particular configuration does not, by itself, exclude an
issue from this model.

## Input sources

| Input source | Trust |
|---|---|
| Client traffic (HTTP, stream, mail) | Untrusted input |
| Upstream responses (proxied backends: HTTP, FastCGI, gRPC, uwsgi, SCGI, memcached, stream, mail) | Untrusted input |
| Responses from external services (DNS resolvers, OCSP responders, mail `auth_http`) | Untrusted input |
| Content files | Untrusted input |
| Configuration inputs, loaded code | Trusted |
| Local file system (permissions, layout, symlinks) | Trusted |

Untrusted input from a configured source can carry
[control inputs](#control-inputs), which are trusted only for their
documented actions.

## Control inputs

When configured to use a client-side proxy, upstream, external service,
or content feature, nginx acts on documented control inputs from that
source. Taking those documented actions is expected behavior.

The table below lists common examples and is not exhaustive; the
documentation of each module and directive defines the exact control
inputs and when they are enabled.

| Source / feature | Examples of control inputs | Action taken by nginx | Enabled by |
|---|---|---|---|
| Client-side proxies | `PROXY` protocol header, `X-Real-IP`, `X-Forwarded-For`, `real_ip_header` | Populating `$proxy_protocol_*` variables; replacing client address/port for access control, variables, and logging | Opt-in (`listen ... proxy_protocol`, `set_real_ip_from`, `geo`/`geoip_proxy`) |
| HTTP upstreams (routing & delivery) | `X-Accel-Redirect`, `X-Accel-Buffering`, `X-Accel-Limit-Rate`, `X-Accel-Charset`, `Priority`, `101 Switching Protocols` | Internal redirects (including `internal` locations), buffering/rate/charset, HTTP/2 stream priority, tunnel on client `Upgrade` | On by default (`X-Accel-*`: disable with `*_ignore_headers`; `101`: when client sends `Upgrade`) |
| HTTP upstreams (caching & failover) | `X-Accel-Expires`, `Cache-Control`, `Expires`, `Set-Cookie`, `Vary`, `304`; status codes; `sticky learn` session IDs | Cache policy and revalidation; `error_page`, retries, and `max_fails`; session-to-server binding | Opt-in (`*_cache`, `*_intercept_errors`, `*_next_upstream`, `sticky learn`; cache headers on once `*_cache` is enabled, disable with `*_ignore_headers`) |
| SSI (upstreams & content files) | SSI commands in response bodies (`<!--#...-->`) | Variable output/assignment; subrequests to any location, including `internal` locations, without access-phase checks | Opt-in (`ssi on`) |
| HTTP auth subrequests | Subrequest status, `WWW-Authenticate`, headers used by `auth_request_set` | Access decision (`2xx` allows, `401`/`403` denies), challenge header, variable assignment | Opt-in (`auth_request`) |
| Mail proxy (`auth_http` & backends) | `Auth-Status`, `Auth-Server`, `Auth-Port`, `Auth-User`, `Auth-Pass`, `Auth-Wait`, `Auth-Error-Code`; backend login replies | Authentication decision, backend address/credentials, retry delay, error reply, transition to raw proxying | Active when mail proxy is configured |
| DNS | `A`, `AAAA`, `CNAME`, `SRV`, `PTR` records | Upstream addresses/ports; SMTP client hostname | Opt-in (`resolver`) |
| OCSP responders | OCSP responses | Client certificate revocation status; stapled responses | Opt-in (`ssl_ocsp`, `ssl_stapling`) |

## Security impact

Confidentiality and integrity have the highest priority. The following
consequences constitute a security impact:

- Access, disclosure, or modification of data contrary to the security
  policy the operator configured.
- Memory corruption (such as out-of-bounds write, use-after-free, or
  double free); a crash caused by memory corruption is not assessed as
  availability-only.
- Out-of-bounds read or use of uninitialized memory that discloses
  process memory.

Errors without memory corruption or disclosure (such as NULL pointer
dereferences, division by zero, stack exhaustion, or out-of-bounds reads
that disclose nothing) are assessed as availability issues.

An availability issue constitutes a security impact when it arises from
input the component is designed to handle and either:

- terminates a worker; or
- causes highly asymmetric, extreme resource consumption that
  substantially impairs service to other traffic and cannot practically
  be bounded by existing controls, such as timeouts, rate limits, or
  buffer sizes, while preserving the intended use of the feature.

Distinguish demonstrated consequences from potential consequences.
A complete exploit is not required, but the claimed impact must be
supported by evidence. What a report names only as possible is not a
claim: the report is assessed on what it shows.

## What qualifies as a vulnerability

A bug in nginx qualifies as a vulnerability under this model when all of
the following apply:

- it is within the [scope](#scope) of this model;
- it is triggered by [untrusted input](#input-sources); and
- it produces a [security impact](#security-impact) defined above.

This model establishes general criteria and cannot anticipate every
scenario. The nginx maintainers evaluate all relevant factors in context
and make the final determination.

Historical CVEs or security advisories issued before this threat model
was established do not override these criteria going forward.

## Issues not considered vulnerabilities

| Issue / Category | Description & Rationale |
|---|---|
| Version disclosure | Exposing the nginx version in the `Server` header, default error pages, or TLS/HTTP Fingerprinting (`server_tokens` is provided for hardening, not as a security boundary). |
| Unescaped client data in logs | Writing raw or control bytes from client requests to `error.log` (or unescaped fields in `access.log`). Log files are not considered a trusted terminal or HTML rendering context; log viewers and ingestion pipelines are responsible for sanitizing output. |
| Protocol-inherent timing and size side channels | Observable differences in response timing or packet/frame sizes inherent to the underlying protocols (e.g., TLS record lengths, HTTP/2 or HTTP/3 framing, compression sizes, or standard upstream response times). |

## Misconfigurations

A valid configuration may behave as specified yet make unintended results
more likely. nginx cannot generally infer whether a combination of
variables and directives suits the operator's intended file, upstream, or
route. Two common cases:

- **Suboptimal configurations.** `proxy_cache_key "$uri";` can map
  different tenants to one cache entry if the backend returns cacheable,
  tenant-specific responses. Such cases can warrant hardening without by
  themselves establishing a vulnerability in nginx.
- **Crossing a trust boundary.** Passing unvalidated untrusted input
  directly into a directive whose parameter represents a trusted
  configuration input or an operator-chosen resource:
  `proxy_pass $http_foo;` hands upstream selection to the client, and
  `root /var/www/$http_host;` hands filesystem path selection to the
  client. The resulting issues, whether unintended access or failures in
  components designed for trusted inputs, are configuration errors, not
  vulnerabilities in nginx.

## Loaded code

Loaded code runs with the privileges of the nginx process and is not a
sandbox boundary, and nginx's internal interfaces are not a trust
boundary for modules. An issue that can be reproduced only with loaded
code is not a vulnerability in nginx, though it may warrant hardening.

## Operator responsibilities

The operator is responsible for:

- protecting configuration inputs, loaded code, and the deployment process;
- setting timeouts, rate limits, and buffer sizes for the deployment;
- restricting access to debug logs and core files, which may contain
  sensitive data;
- choosing which upstream servers, auth services, and address sources to
  trust;
- ensuring the configuration exposes only intended files, upstreams,
  and data.

---

## Scanner scope note: HTTP/3 and QUIC

`ngx_http_v3_module` (`src/http/v3/`) and the QUIC transport layer
(`src/event/quic/`) are **explicitly in scope** for this scan and enabled
in both builds, even though the module documentation still carries an
experimental note. `ngx_http_perl_module` remains excluded as experimental
and is not built.

## Severity guidance for OSS Scanner

Rate qualifying vulnerabilities strictly by demonstrated impact under the
[Security impact](#security-impact) criteria above:

- **Critical**
  - Remote code execution or controllable memory corruption (heap/stack
    buffer overflow, use-after-free, double free) reachable from
    untrusted client traffic in a realistic production configuration.
  - Escalation from nginx worker privileges to master process privileges,
    or arbitrary host file read/write bypassing configured access controls.
  - Bypass of authentication, TLS client certificate verification
    (`ssl_verify_client`, `ssl_ocsp`), or access-control directives
    exposing protected resources across a configured security policy.
- **High**
  - Memory corruption (use-after-free, double free, out-of-bounds write)
    or out-of-bounds / uninitialized memory read disclosing process
    memory (such as keys, cookies, or cross-request buffers) where code
    execution is not demonstrated.
  - Cross-request data disclosure or modification, cache poisoning, or
    HTTP request/response smuggling violating configured security policy.
  - Memory corruption reachable from untrusted upstream responses,
    external service responses (DNS, OCSP, mail `auth_http`), or content
    files (such as MP4, image filter, XSLT, or JSON inputs).
- **Medium**
  - Worker process crash (`SIGSEGV`, `SIGABRT`, NULL pointer dereference,
    division by zero, stack exhaustion) triggered reliably by untrusted
    client traffic or external service responses without memory
    corruption or memory disclosure. (Worker crashes triggered only by
    upstream responses are out of scope.)
  - Highly asymmetric, extreme resource consumption triggered by
    untrusted input that substantially impairs service to other traffic
    and cannot practically be bounded by existing directives (timeouts,
    rate limits, buffer sizes) while preserving intended feature use.
- **Low**
  - Limited confidentiality/integrity defects or availability issues
    requiring unusual but still valid non-contrived production
    configurations or strict runtime conditions.

## Build layout and how to exercise the code

Both builds and the official integration test suite are pre-installed for
offline use:

- `/src/objs/nginx` — reference build (`clang`, `-g -O1 -fno-omit-frame-pointer`,
  `--with-debug`), with standard HTTP, HTTP/2, HTTP/3 (QUIC), Stream, Mail,
  SSL, JSON, MP4, XSLT, Image Filter, GeoIP, and Control API modules.
- `/src/objs-asan/nginx` — sanitized build (`clang`, `-g -O0
  -fno-omit-frame-pointer -DNGX_DEBUG_PALLOC=1 -DNGX_DEBUG_MALLOC=1
  -fsanitize=address -fsanitize-address-use-after-scope`, `--with-debug`).
- `/opt/nginx-tests` — official `Test::Nginx` Perl integration test suite.

Useful offline commands from `/src` (note: because the scanner shell runs
as `root` and nginx drops worker privileges to `nobody` while
`Test::Nginx` creates `0700` temp directories, run `prove` via
`runuser -u nobody --`):

```bash
# Inspect enabled modules and build flags
/src/objs-asan/nginx -V

# Run integration tests against the ASan build
runuser -u nobody -- env \
    TEST_NGINX_BINARY=/src/objs-asan/nginx \
    prove -I /opt/nginx-tests/lib /opt/nginx-tests/http_location.t

# Run HTTP/3 (QUIC) tests against the ASan build
runuser -u nobody -- env \
    TEST_NGINX_BINARY=/src/objs-asan/nginx \
    prove -I /opt/nginx-tests/lib /opt/nginx-tests/h3_headers.t

# Run a test with verbose output and error.log printed on exit
runuser -u nobody -- env \
    TEST_NGINX_VERBOSE=1 TEST_NGINX_CATLOG=1 \
    TEST_NGINX_BINARY=/src/objs-asan/nginx \
    prove -v -I /opt/nginx-tests/lib /opt/nginx-tests/proxy.t

# Rebuild the ASan or reference binary after editing C files under /src
make -f /src/objs-asan/Makefile -j"$(nproc)"
make -f /src/objs/Makefile -j"$(nproc)"
```
