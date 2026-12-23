# Threat model

The Node.js threat model is the "The Node.js threat model" section of
[`SECURITY.md`](https://github.com/nodejs/node/blob/main/SECURITY.md), at
`/src/SECURITY.md` in the image. It is authoritative over this file. Read it in
full before scanning, and check every candidate finding against it before
reporting. Most reports the project receives are rejected because they ignore
it.

## What Node.js is and where untrusted input enters

Node.js is a JavaScript runtime: V8, libuv, a C++ layer (`src/`), and a
JavaScript standard library (`lib/`). Node.js trusts the code it is asked to
run (JavaScript, WASM, native addons, every npm dependency), the inputs that
code passes to its APIs, the operating system, the file system, the
environment, the command line, and inspector connections.

Node.js does **not** trust:

- Data from the remote end of inbound network connections, parsed or validated
  by Node.js before the application sees it: HTTP/1.1 (`llhttp`, `lib/_http_*`),
  HTTP/2 (`nghttp2`, `src/node_http2.cc`), TLS (`src/crypto/`, `lib/_tls_*`),
  WebSocket and `fetch` (undici), `net`/`dgram` framing.
- Data from the remote end of outbound connections (HTTP clients, DNS via
  c-ares), except for payload size.
- Consumers of data protected with Node.js crypto APIs (`node:crypto`,
  WebCrypto).
- Content of files and streams opened through Node.js APIs.

A vulnerability is a Node.js defect that lets one of these untrusted elements
cause loss of confidentiality or integrity, or unavailability of the runtime,
while the application uses documented, stable APIs correctly.

## Components that matter most

1. HTTP/1.1 and HTTP/2 parsing and state machines, server side first: request
   smuggling, header/framing confusion, memory safety, unrecoverable crashes
   and asymmetric resource exhaustion from a remote peer.
2. TLS and certificate handling: hostname/SAN verification
   (`tls.checkServerIdentity`), session handling, crashes during handshake.
3. Crypto and WebCrypto bindings: wrong results, missing checks, memory safety
   in `src/crypto/`.
4. Other C++ code reachable from network or file data: `Buffer`, string
   decoding and encoding, `zlib`/brotli/zstd streams, URL parsing (ada), DNS,
   streams.
5. The Permission Model (`--permission`), within the three lanes described in
   `SECURITY.md`. Only a bypass by an untrusted element, without trusted code
   already misbehaving in the process, is a vulnerability.

## Out of scope

See "Examples of non-vulnerabilities" in `SECURITY.md` for the full list. In
particular, do not report:

- Anything that needs attacker-controlled JavaScript, WASM, addon or FFI code
  in the process, including forging internal handles, reaching internal
  bindings (`process.binding`, `--expose-internals`), or crashing the process
  through odd arguments to public APIs ("same-process self-harm").
- Application misuse: unsanitized input passed to `fs`, `path`,
  `child_process`, `vm`, `node:sqlite`, `writeEarlyHints()` and so on;
  prototype pollution that needs attacker-controlled input to an API; missing
  `'error'` handlers; application callbacks that throw.
- `node:vm` as a sandbox, the V8 sandbox, `node:vfs`, `node:wasi` file system
  isolation.
- Experimental features at stability 1.0 or 1.1 behind an `--experimental-*`
  flag, features behind compile-time or V8 flags, QUIC and HTTP/3,
  experimental platforms.
- The inspector protocol, the build system (`configure`, `Makefile`, `tools/`),
  the test suite, benchmarks and documentation tooling.
- Module resolution and search paths, documented configuration files and
  environment variables.
- Large responses on outbound connections, and DoS that fails any of the
  criteria in the "Denial of Service (DoS) vulnerabilities" section.
- Defense-in-depth improvements.
- npm and Corepack (`deps/npm`, `deps/corepack`): they are separate projects.
- Bugs inside vendored dependencies (`deps/`: V8, OpenSSL, libuv, llhttp,
  nghttp2, c-ares, undici, zlib, SQLite, ada, simdjson and others) that are not
  reachable through Node.js in a default build, or that are plain upstream
  bugs with no Node.js-specific angle. Pure V8 engine bugs belong to the V8
  project. A dependency bug that an untrusted network peer can reach through a
  stable Node.js API is in scope; say which dependency and version.

## How to exercise it

- `/src/node` (`/src/out/Release/node`) is a release build of the checkout,
  configured as the official binaries are.
- Tests: `python3 tools/test.py parallel/test-http-*` (suites live in
  `test/parallel`, `test/sequential`, `test/pummel`; fixtures, including TLS
  keys and certificates, in `test/fixtures`). C++ unit tests:
  `out/Release/cctest`.
- Rebuild after a patch with `make -j"$(nproc)"` (it drives Ninja). Changes
  under `lib/` need a rebuild too, since the JavaScript is compiled into the
  binary.
- For memory-safety work, `./configure --ninja --enable-asan` or
  `./configure --ninja --debug`, then `make`. A full rebuild takes a long
  time.
- A proof of concept should be a short script for the built `node` that plays
  the application correctly (for example a plain `http.createServer`), plus a
  separate client script or raw bytes that play the untrusted peer over a
  loopback socket.

## How we rate severity

We score with CVSS 3.x as on HackerOne, then apply these rules:

- **Critical**: remote code execution or memory corruption with plausible
  control, reachable by an unauthenticated network peer in a default
  configuration.
- **High**: HTTP request smuggling or response splitting caused by Node.js
  parsing; certificate or hostname validation bypass; crypto flaws that expose
  plaintext or keys; out-of-bounds read or write, use-after-free or
  uninitialized memory disclosure reachable from untrusted data; a remote,
  unauthenticated, deterministic process crash or hang of a default server
  with a handful of requests.
- **Medium**: DoS that meets all the DoS criteria but needs a non-default yet
  documented and stable configuration, or sustained traffic with a clear
  asymmetry; Permission Model bypasses that qualify as vulnerabilities;
  issues that need unusual but supported settings.
- **Low**: limited information exposure and issues with narrow preconditions.

Rate what is demonstrated. A memory-safety bug without a demonstrated path
from untrusted input is a regular bug, not a vulnerability. If a finding is a
"security-interest bug" in the terms of `SECURITY.md` (real defect, no
Node.js-owned boundary crossed), rate it low and say so.

## Deduplication

Report one root cause once, against `main`. Say which release lines are
affected when it can be determined from the code (`git tag`, `CHANGELOG.md`
and `doc/changelogs/`), since fixes are backported to all supported lines.
