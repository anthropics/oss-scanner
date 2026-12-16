# njs (NGINX JavaScript) threat model

This document defines the scope, trust boundaries, configuration rules, and
severity criteria for security scanning of `njs` (`ngx_http_js_module`,
`ngx_stream_js_module`, engine bindings, and runtime modules).

## Terms

- **Vulnerability**: a flaw in `njs` C code or design that an attacker can
  trigger through untrusted input—under a sound, non-contrived `nginx.conf` and
  JavaScript handler—to access or modify unauthorized data, corrupt memory,
  violate request or connection isolation, or disrupt NGINX worker processes.
- **Trusted input**: `nginx.conf`, included configuration files, TLS
  certificates and keys, operator-provided data files read at startup or reload,
  and the operator's JavaScript modules loaded via `js_import`.
- **Untrusted input**: network bytes supplied or influenced by an attacker at
  runtime.

## Scope and engine priority

`njs` integrates JavaScript execution into NGINX via two modules
(`ngx_http_js_module` and `ngx_stream_js_module`) and supports two engines
selectable via `js_engine`:

1. **QuickJS backend (`js_engine qjs;` — primary target)**:
   - NGINX integration and fetch/shared-dict/headers bindings: `nginx/*.c`
   - QuickJS core glue and external modules: `src/qjs*.c`, `external/qjs_*.c`
   This is the recommended production engine and the highest-priority target.
2. **Built-in njs engine (`js_engine njs;` — deprecated since 1.0.0, secondary)**:
   - Core VM/runtime and external modules: `src/njs_*.c`, `external/njs_*.c`
   Runtime bugs reachable from untrusted data through realistic handlers remain
   in scope, though lower priority than QuickJS and `nginx/` module code.

### Out of scope

- **The standalone CLI shell (`external/njs_shell.c`) and build/test tooling**
  (`auto/`, `test/`, `nginx/t/`, `utils/`). `build/njs` is a developer and test
  utility; interactive shell commands, CLI flags, and REPL helpers are not
  exposed to network attackers.
- **Bugs inside third-party upstream libraries themselves** (QuickJS upstream
  engine, OpenSSL, libxml2, PCRE2, zlib), *unless* caused by incorrect API
  usage, lifetime management, allocator hooks, or missing bounds/error checks
  in `njs` wrapper code.

## Attacker model and trust principles

1. **Configuration and loaded JavaScript are trusted**: the operator controls
   `nginx.conf` and `js_import` scripts. `njs` is not a sandbox against a
   malicious operator or script author.
2. **Downstream client traffic is the primary untrusted input**: HTTP request
   lines, URIs, query strings, headers, cookies, request bodies, and TCP/UDP
   stream payloads inspected or transformed by `js_*` directives, as well as
   structured payloads carried in them (JSON, XML/SAML, JWT/JWS/JWE, compressed
   or Base64/UTF-8 data).
3. **Side-call peers (`ngx.fetch()`, `r.subrequest()`)**: endpoints contacted by
   `njs` during request processing (such as auth services, IdP/OIDC endpoints,
   or internal APIs) are generally operator-selected rather than arbitrary
   attacker-chosen hosts. However:
   - response bytes received by `njs` must still not corrupt memory, crash a
     worker process, or leak/poison state across unrelated requests;
   - protocol or framing desynchronization on responses qualifies as a security
     issue only when there is a realistic cross-trust-boundary impact (for
     example, client-influenced response data from a standard HTTP server), not
     when a PoC relies on a custom attacker-owned TCP server with artificial
     packet splitting/timing that already controls the target endpoint's
     responses.
4. **State and request isolation**: NGINX workers serve concurrent unrelated
   requests and reuse QuickJS contexts (`js_context_reuse`), keepalive
   connections (`js_fetch_keepalive`), and shared memory zones
   (`js_shared_dict_zone`). Processing one request must never leak memory,
   pending JS exceptions, timers, or buffered data into another request.

## Non-contrived `nginx.conf` and JavaScript configurations

Reaching a bug in `njs` normally requires an `nginx.conf` and a JavaScript
module loaded via `js_import`. **Custom `nginx.conf` directives and operator
JavaScript are allowed as part of a vulnerable setup, provided both are
realistic and non-contrived.**

Apply these rules to every candidate finding:

> **1. Does the complexity of the bug live in `njs` C code, or in `nginx.conf` / JS?**
> Both `nginx.conf` and the JavaScript handler must look like normal production
> NGINX deployments (request routing, auth/JWT/SAML validation, header or body
> inspection/transformation, `ngx.fetch()` side calls, `ngx.shared`
> caching/rate-limiting, stream `preread`/`filter`).
>
> **2. Remove the `njs` bug — are `nginx.conf` and the JS handler still a
> sensible, non-defective configuration?**
> If a competent operator would deploy that configuration and expect `njs` to
> handle arbitrary client traffic safely, the finding is **in scope**. If the
> setup is artificial or already defective on its own, it is **out of scope**.
>
> **3. Do not build contrived `nginx.conf` or JS scaffolding to chase RCE.**
> Any controllable memory corruption (UAF, buffer overflow, type confusion) is
> already rated High/Critical based on realistic input reachability; a weaponized
> RCE exploit is not required and does not raise priority if achieved through
> unrealistic configuration gymnastics. Keep `nginx.conf` and JS minimal and
> representative, and demonstrate memory errors with ASan/UBSan.

### Examples of IN-SCOPE setups

- A `js_content` or `js_access` handler that parses or verifies client input
  with `xml.parse()`, `JSON.parse()`, `querystring.parse()`,
  `Buffer.from(x, 'base64')`, `TextDecoder`, `zlib`, or
  `crypto.subtle.verify()`, triggering memory corruption, an out-of-bounds read,
  a signature verification bypass, or an XML canonicalization discrepancy.
- A handler passing client-derived values into `ngx.fetch()`, `Headers`,
  `r.subrequest()`, or `r.headersOut` and triggering lifecycle/re-entrancy UAF,
  outbound HTTP header/request-line framing injection, or `js_context_reuse`
  state corruption.
- Concurrent requests reading, writing, or evicting entries in `ngx.shared`
  (`js_shared_dict_zone`) with client-derived keys or values, causing slab or
  rbtree corruption, type/expiry confusion, or cross-request memory errors.
- A stream `js_filter` or `js_preread` callback processing split TCP/UDP chunks
  and triggering buffer lifetime or re-entrancy bugs in `ngx_stream_js_module`.

### Examples of OUT-OF-SCOPE (contrived or defective) setups

- **Contrived `nginx.conf` topologies**: artificial multi-stage self-proxying,
  recursive `error_page` / internal-redirect / subrequest ping-pong loops,
  pathological buffer or shared-zone sizes (e.g., tiny byte-sized buffers or
  slab zones tuned solely to force a specific allocator layout), or chaining
  unrelated directives purely to groom heap/pool state.
- **Hostile JS / compiler / bytecode bugs**: lexer, parser, AST, bytecode
  generator, module loader, or VM opcode bugs triggered by crafted JavaScript
  source code, `eval()`, or `Function()`.
- **Contrived JS gymnastics**: custom `Proxy` traps, getter/`valueOf`/`toString`
  side effects mutating arguments or prototypes mid-API-call, detached
  `ArrayBuffer` callbacks crafted to confuse a C builtin, `Object.seal` /
  `Object.freeze` surgery on internal objects, or JS heap/stack grooming.
- **Defective operator config or script logic**:
  - Passing unvalidated client input into filesystem paths
    (`fs.readFileSync(r.args.f)`), arbitrary `ngx.fetch(r.args.url)` SSRF
    targets, or `r.return(302, r.args.u)` open redirects. Choosing which
    resource to access is the script author's responsibility, *unless* `njs`
    violates its documented API contract (for example, an `http`/`https`-only
    interface unexpectedly accessing a local `unix:` socket).
  - Cryptographically broken caller code, such as unauthenticated `AES-CTR` or
    `AES-CBC` decryption with an attacker-controlled IV/counter and no MAC or
    length check.
  - Regular-expression backtracking (ReDoS) in operator-authored regexes, or
    memory growth from reading unbounded bodies without standard NGINX limits.

## Protocol framing responsibility

While the script chooses *which* target URL or header value to use, **`njs` owns
the framing integrity of HTTP messages it constructs** (such as outbound
`ngx.fetch()` requests, `Headers` objects, and `r.headersOut`). If a sound
script passes a client-derived string as a header value, URL component, or body
into an `njs` HTTP API, `njs` must either serialize it without breaking HTTP
message boundaries or reject it cleanly—never allow silent CRLF header or
request-line injection or conflicting `Content-Length` / `Transfer-Encoding`
framing. (Raw byte-stream interfaces such as stream `s.send()` do not interpret
framing.)

## Security impact and severity rubric

Rate findings by realistic impact under a sound NGINX + `njs` deployment, not by
raw CVSS mechanics alone. Confidentiality, integrity, and memory corruption
outrank availability-only crashes.

- **Critical**
  - Remote code execution or controllable memory write (heap/stack buffer
    overflow, use-after-free with controllable object or `JSContext`/`njs_vm_t`
    lifetime corruption) reachable from untrusted client traffic in a realistic
    configuration.
  - Escalation from NGINX worker privileges to master process privileges, or
    arbitrary host file read/write bypassing configured boundaries.
  - Complete authentication or signature verification bypass in `crypto`,
    `WebCrypto`, or `xml` (e.g., SAML/JWT signature or XML exclusive C14N
    verification accepting forged payloads).
- **High**
  - Memory corruption (UAF, double free, type confusion, out-of-bounds write,
    or multi-kilobyte out-of-bounds heap read disclosing cross-request memory
    such as keys, cookies, or tokens) where code execution is not demonstrated.
  - Cross-request data disclosure or modification via `js_context_reuse`,
    `ngx.shared`, or subrequest/keepalive isolation bugs, or bypass of
    `js_access` authorization decisions.
  - Outbound HTTP request smuggling or request-line/header injection in
    `ngx.fetch()` reachable from client input.
- **Medium**
  - Worker process crash (`SIGSEGV`, `SIGABRT`, null-pointer dereference,
    assertion failure) triggered reliably by untrusted network input without
    memory corruption.
  - Highly asymmetric CPU/memory/connection exhaustion triggered by small
    untrusted inputs that impairs other traffic and cannot be bounded by
    standard NGINX directives (`client_max_body_size`, timeouts, buffer sizes).
  - Memory corruption reachable only from malformed side-call (`ngx.fetch()`)
    responses without a client-side trigger, or limited uninitialized/OOB memory
    reads without cross-request secret disclosure.
- **Low**
  - Protocol-compliance defects requiring a custom non-compliant upstream peer
    or artificial socket timing, small non-accumulating leaks on uncommon error
    paths, or issues reachable only through borderline script patterns.

## Build layout and how to exercise the code

All builds and test suites are pre-installed for offline use:

- `/src` — `njs` checkout:
  - `/src/build/njs`, `/src/build/njs_unit_test` — reference build with QuickJS
    enabled (`clang`, `-g -O1 -fno-omit-frame-pointer`).
  - `/src/build-asan/njs`, `/src/build-asan/njs_unit_test` — Clang ASan + UBSan
    build with `--debug=YES --debug-memory=YES` and QuickJS (ASan) enabled.
- `/opt/nginx/objs/nginx` — reference NGINX build with `ngx_http_js_module` and
  `ngx_stream_js_module` statically linked and QuickJS enabled.
- `/opt/nginx-asan/objs/nginx` — sanitized NGINX build (`clang`, `--with-debug`,
  `-DNJS_DEBUG_MEMORY=1 -DNGX_DEBUG_PALLOC=1 -DNGX_DEBUG_MALLOC=1`, ASan,
  QuickJS with ASan).
- `/opt/nginx-tests` — `Test::Nginx` Perl integration harness.
- `/opt/quickjs`, `/opt/quickjs-asan` — QuickJS static libraries and headers.

Useful offline commands from `/src` (note: because the scanner shell runs as
`root` and NGINX drops worker privileges to `nobody` while `Test::Nginx` creates
`0700` temp directories, run `js_test` and `prove` via `runuser -u nobody --`):

```bash
# Run CLI unit, internal library, and JS test suites (both engines)
runuser -u nobody -- make -f build-asan/Makefile unit_test lib_test js_test

# Run a JS script on QuickJS or the built-in njs engine
/src/build-asan/njs -n QuickJS repro.js
/src/build-asan/njs -n njs repro.js

# Run NGINX integration tests (built-in engine and QuickJS engine)
runuser -u nobody -- env \
    TEST_NGINX_BINARY=/opt/nginx-asan/objs/nginx \
    prove -I /opt/nginx-tests/lib nginx/t/js_fetch.t

runuser -u nobody -- env \
    TEST_NGINX_BINARY=/opt/nginx-asan/objs/nginx \
    TEST_NGINX_GLOBALS_HTTP='js_engine qjs;' \
    TEST_NGINX_GLOBALS_STREAM='js_engine qjs;' \
    prove -I /opt/nginx-tests/lib nginx/t/js_fetch.t

# Rebuild NGINX + njs after editing C files under /src
make -C /opt/nginx-asan -j"$(nproc)"
```
