# Envoy threat model

Envoy is an L3/L4/L7 proxy. It is deployed at the edge of networks facing the Internet, as an API gateway, and as the
data plane of service meshes, where it sits between services that do not trust each other. Its configuration comes
from a bootstrap file and from a management server over xDS.

This file adapts Envoy's own threat model for the scanner. The authoritative documents are in the checkout, and they
win wherever this file differs from them:

- `/src/docs/root/intro/arch_overview/security/threat_model.rst`: the threat model.
- `/src/SECURITY.md`: the security release process, which rates severity with CVSS.
- `/src/source/extensions/extensions_metadata.yaml`: the `status` and `security_posture` of every extension.
- `/src/docs/root/configuration/best_practices/edge.rst`: the configuration Envoy expects at the edge.

## What we protect

1. Confidentiality and integrity of the traffic Envoy carries: no data, credentials or headers move between streams,
   connections, clients or tenants, and no request reaches an upstream other than the one the configuration routes it
   to.
2. Enforcement of policy: filters that decide access (for example `rbac`, `jwt_authn`, `ext_authz` as a client,
   `oauth2`, `csrf`), route matching, path normalization, header sanitization (`x-envoy-*` internal headers,
   `x-forwarded-for` and `use_remote_address`), and TLS peer validation do what the configuration says, and an
   attacker cannot make Envoy and its upstream disagree about where one request ends and the next begins.
3. Memory safety and the integrity of the Envoy process.
4. Availability of the data plane, within the limits stated under "What counts as a vulnerability".

## Attacker positions

- Untrusted downstream client. The main attack surface and the highest severity. The attacker controls every byte
  sent to any listener: TCP, TLS handshakes, the PROXY protocol header when the listener accepts it, HTTP/1.1, HTTP/2,
  HTTP/3 and QUIC, UDP, WebSocket and CONNECT tunnels, gRPC, and the protocols of the network filters. Assume they can
  open many connections and streams, but not that they can exceed the limits the edge configuration sets.
- Untrusted upstream server. The attacker controls the responses of an upstream Envoy forwards to. Envoy's core is
  hardened against untrusted upstreams. An extension is only when its `security_posture` is
  `robust_to_untrusted_downstream_and_upstream`.
- Untrusted tenant configuration. A management server may pass on configuration written by a tenant it does not
  trust, for example a regular expression in a header match of a `RouteConfiguration`. Envoy should withstand
  malicious values in such fields. The fields a tenant may plausibly control are those of routes, virtual hosts and
  per-route filter configuration; listeners, clusters, bootstrap and secrets are the operator's.
- Trusted, and out of scope as attackers: the management server and the xDS wire protocol, the bootstrap file and
  command line, the admin interface (it must never be exposed), the filesystem, environment and runtime layers on
  disk, the hot restart peer, the code of Lua scripts, Wasm modules and dynamic modules, and the services Envoy calls
  while it processes a request (`ext_authz` and `ext_proc` servers, rate limit services, credential providers, tracing
  and access log collectors), unless the documentation of the extension says it treats one of them as untrusted.
  The Lua and Wasm runtimes themselves must still withstand untrusted traffic when the script is trusted.

## What is in scope

- The core: `/src/source/common`, `/src/source/server`, `/src/source/exe`, and the HTTP, TCP, UDP and TLS code they
  use.
- Extensions in `/src/source/extensions` whose `status` is `stable` and whose `security_posture` matches the attacker
  position. Look the extension up by name (for example `envoy.filters.http.jwt_authn`) in
  `/src/source/extensions/extensions_metadata.yaml`; `/src/source/extensions/extensions_build_config.bzl` maps the name
  to its directory.
    - `robust_to_untrusted_downstream_and_upstream`: in scope from both directions.
    - `robust_to_untrusted_downstream`: in scope from downstream. From an untrusted upstream, only confidentiality and
      integrity issues count, not availability.
    - `data_plane_agnostic`: no data plane exposure; only untrusted tenant configuration reaches it.
    - `requires_trusted_downstream_and_upstream` and `unknown`: out of scope for attacks from the data plane.
- Where `extensions_metadata.yaml`, the docs and the API annotations disagree about how mature a feature is, the most
  stable claim applies. These are in scope even where an older doc or annotation calls them alpha, experimental or
  work in progress: HTTP/3 and QUIC, upstream and downstream, including the fallback from HTTP/3 to TCP; io_uring,
  through `io_uring_options` of the default socket interface; the oghttp2 HTTP/2 codec, through `use_oghttp2_codec`;
  the DNS filter; and the UDP proxy, including routing through `matcher` or the deprecated `cluster` field.
- Code in third-party dependencies (BoringSSL, nghttp2, QUICHE, which holds the Balsa HTTP/1 parser, oghttp2 and the
  QUIC and HTTP/3 stack, protobuf, RE2 and others) counts when untrusted traffic or tenant configuration reaches it
  through Envoy. Their sources are not in the image; `/src/MODULE.bazel` names the version of each. Report the
  problem against the Envoy entry point, name the dependency and its version, and say that the root cause is
  upstream.

## What is out of scope

- Anything that only fails in a debug build. `ASSERT` and `SLOW_ASSERT` are compiled out of release builds. `ENVOY_BUG`
  aborts only in debug builds; in a release build it logs and increments a counter, and the code after it runs. Check
  every finding against the release binary, `/opt/envoy/bin/envoy`.
- Build configurations other than the published release: TLS libraries other than BoringSSL, other allocators, and
  non-default `--define` options.
- Extensions with `status: alpha` or `status: wip` in `extensions_metadata.yaml`, and the whole of `/src/contrib/`.
  These are only supported in trusted deployments and are not covered by the Envoy security team.
- Configuration fields marked `deprecated = true` in the protos under `/src/api/`, except the UDP proxy's `cluster`.
- Behavior that needs `allow_metadata` set on HTTP/2 or HTTP/3, which the API marks as not implemented and not for use.
  How Envoy handles METADATA frames while `allow_metadata` is unset is in scope.
- Behavior that needs a runtime guard which defaults to false (`FALSE_RUNTIME_GUARD` in
  `/src/source/common/runtime/runtime_features.cc`). A code path that the guard enables but a regular configuration
  field also enables is in scope through that field: for example the oghttp2 HTTP/2 codec, through `use_oghttp2_codec`.
- Lack of safe defaults. Envoy does not claim to be safe from resource exhaustion with its default settings; operators
  must configure timeouts, buffer limits, the overload manager and circuit breakers. Reproduce availability findings
  with the edge configuration (see "How to exercise it"); an issue that its limits already prevent is not a report.
- Brute force: floods, slow clients that a timeout covers, and exhaustion with an amplification below 100x.
- `/src/mobile/` (Envoy Mobile), `/src/test/`, `/src/tools/`, `/src/ci/`, `/src/examples/`, `/src/configs/`,
  `/src/docs/`, `/src/bazel/` and the build system. A crash in a fuzz harness rather than in Envoy is not a report.
- Issues that only show with the `debug` or `trace` log level, which production deployments do not use, are low at most.

## What counts as a vulnerability

- Memory corruption (out-of-bounds read or write, use-after-free, double free, type confusion, use of uninitialized
  memory) reachable from an in-scope attacker position.
- Loss of confidentiality or integrity, whatever the component's posture says about availability: request smuggling
  and desync between Envoy and an upstream, header or CRLF injection, one client's data or credentials reaching another
  client or the wrong upstream, a bypass of an access-control filter, of route matching or of path normalization, a
  failure to strip or overwrite internal headers, accepting a TLS peer that the validation context should reject, or
  disclosure of process memory.
- Query of death: a crash of the release binary (`SIGSEGV`, `RELEASE_ASSERT`, `PANIC`, an uncaught exception,
  `std::terminate`, an abort) or a hang of a worker thread, triggered by traffic from an attacker position that the
  affected component is hardened against.
- Resource exhaustion in a component hardened against the attacker's position that no existing timeout or limit
  covers (or where a short timeout is impractical) and that is either
    - memory use 100x or more above the configured header or watermark limits (for example a 10 KiB request that makes
      Envoy hold 1 MiB), or
    - CPU use 100x or more above what the attacker spends.
  Measure and state the ratio.
- Untrusted tenant configuration that leads to any of the above.

Every report needs a reproduction, run in this image (see "How to exercise it"), from one of the attacker positions
above: a configuration that `envoy --mode validate -c` accepts and a client, plus an upstream or tenant configuration
when that is the attacker, that triggers the issue in the release binary `/opt/envoy/bin/envoy`. For memory
corruption that the release binary survives, an input that makes a fuzzer in `/opt/envoy/fuzz/` report the
AddressSanitizer error also counts, if the input is traffic or configuration that the attacker could send to a real
Envoy. Only the part the attacker controls may be hostile; the rest of the configuration is the operator's. A finding
without such a reproduction is not a report: that includes one found only by reading code, and one that fails only an
`ASSERT` or `ENVOY_BUG` of a debug build.

## Severity

Envoy scores each issue with CVSS 3.1 (see `/src/SECURITY.md`). Use these bands, which match how Envoy has rated its
past advisories:

- Critical: memory corruption with a demonstrated or clearly plausible path to code execution, or disclosure of other
  users' traffic or credentials at will, reachable by an untrusted downstream client in a common configuration of the
  core or of a stable extension hardened against downstreams.
- High: a query of death from untrusted downstream traffic in a common configuration; request smuggling, desync or a
  bypass of an access-control filter, route match or path normalization by an untrusted downstream client; acceptance
  of a TLS peer that validation should reject; disclosure of process memory; memory corruption reachable from
  untrusted input without a demonstrated path to code execution; any of these from an untrusted upstream in a
  component hardened against upstreams.
- Medium: resource exhaustion that meets the criteria above; any of the High issues when it needs an uncommon (but not
  deprecated or runtime-guarded) configuration; an issue reachable only through untrusted tenant configuration;
  disclosure of limited information, such as internal headers.
- Low: defense-in-depth hardening, and issues that need `debug` or `trace` logging. Envoy receives reports of Medium
  severity and above only, so do not file Low ones.

Memory corruption without a demonstrated path to code execution is capped at High.

## How to exercise it

Envoy cannot be built in the scanning environment: a build needs the network for its Bazel dependencies and hours of
CPU time. Do not try. The image holds binaries that Envoy CI and OSS-Fuzz built instead.

- `/opt/envoy/bin/envoy` (`envoy` on `PATH`): the release build as it is published in the `envoyproxy/envoy` images,
  with its debug info in `envoy.dwp` beside it. `/opt/envoy/COMMIT` names the commit it was built from, which may be a
  few commits behind `git -C /src rev-parse HEAD`; check with `git -C /src diff $(cat /opt/envoy/COMMIT) HEAD -- <path>`
  that the code you report on is the same in both. On a fatal signal Envoy logs a backtrace with function names but
  no line numbers (`/src/tools/stack_decode.py` gives wrong lines for this binary). For files, lines and arguments,
  run Envoy under lldb, which reads `envoy.dwp`:
  `lldb -b -O 'settings set target.disable-aslr false' -o run -k 'bt 30' -- envoy -c <config> --concurrency 1`
  prints the stack when Envoy crashes. Do not use gdb: it crashes on the debug info of this binary.
- `/opt/envoy/harness/`: `edge.yaml` is the configuration of `edge.rst`, listening with TLS on port 10443 for
  `example.com`, with the admin interface on `127.0.0.1:9090`, routing to an HTTP/2 upstream on `127.0.0.1:8080`.
  `upstream.py` is that upstream: it echoes each request as JSON, and it is the place to play a malicious upstream. Run
  them with `setsid python3 upstream.py &` and `setsid envoy -c edge.yaml --concurrency 1 --log-path /tmp/envoy.log &`,
  then `curl -k --http2 --resolve example.com:10443:127.0.0.1 https://example.com:10443/`. Copy `edge.yaml` and add the
  filter or listener under test; `envoy --mode validate -c <file>` checks a configuration. The admin interface serves
  `/ready`, `/stats`, `/memory`, `/config_dump` and `/quitquitquit`. If `/opt/envoy/harness/BROKEN` exists, the harness
  did not work when the image was built, and it says why.
- `/opt/envoy/fuzz/`: AddressSanitizer builds of Envoy's fuzz tests from OSS-Fuzz, built from the commit in
  `/opt/envoy/fuzz/COMMIT` (days or weeks behind HEAD; diff as above). Confirm memory-safety findings with them:
  `/opt/envoy/fuzz/<name> <input>` runs one input. Most inputs are text protobufs whose schema is next to the test's
  source: `/src/test/integration/capture_fuzz.proto` for `h1_capture_fuzz_test` (raw downstream and upstream bytes
  through a full Envoy), `/src/test/integration/h2_capture_fuzz.proto` for `h2_capture_fuzz_test`,
  `/src/test/common/http/codec_impl_fuzz.proto` for `http1_codec_impl_fuzz_test` and `http2_codec_impl_fuzz_test`,
  and `/src/test/common/http/conn_manager_impl_fuzz.proto` for `conn_manager_impl_fuzz_test`. For any other fuzzer,
  `grep -rn 'name = "<name>"' /src/test --include=BUILD` finds its rule, whose `srcs` and `corpus` show the input
  format and examples. The release binary uses
  tcmalloc and often survives a small heap overflow, so a clean run of it does not rule one out. If
  `/opt/envoy/fuzz/MISSING` exists, no fuzzers were available, and it says why.
- Clients: `curl` (`--http1.1`, `--http2`, `--http2-prior-knowledge`), `nghttp` and `h2load`, Python with `h2`,
  `hpack` and `hyperframe` for hand-made HTTP/2 frames, `aioquic` for QUIC and HTTP/3, `websockets`, `openssl s_client`,
  `socat` and `nc` for raw bytes.
- The scanning machine has 2 CPUs and 8 GB of memory. Run Envoy with `--concurrency 1` or `2`.
- Tests show intended behavior: unit tests mirror `/src/source/` under `/src/test/`, and `/src/test/integration/` has
  end-to-end tests with configurations for most features. Configuration reference is in the protos under
  `/src/api/envoy/` and in `/src/docs/root/configuration/`.
- The git history in `/src` is complete and has the release tags (`v1.N.M`), so you can find the commit that introduced
  a bug and the releases that contain it.
