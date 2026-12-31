# Tarantool threat model

Tarantool is an in-memory database and application server written
in C with a LuaJIT runtime. It exposes a binary IPROTO protocol
(MsgPack) for client and replication connections, SQL, and a Lua
API. This file describes what the scanner should treat as
untrusted input and how to rate findings.

## Components and entry points

- IPROTO (src/box/iproto*, src/box/xrow*): client requests, authentication,
  replication streams and the admin console. This is the primary network
  attack surface.
- SQL (src/box/sql): parsing, planning and execution of untrusted SQL; stored
  procedures and user-defined functions may execute Lua or C.
- Storage engines (src/box/memtx*, src/box/vinyl*, src/box/xlog*, snapshot
  code): tuple and index formats, WAL and snapshot parsing on recovery.
- Codecs: msgpack, JSON, YAML, CSV, decimal, datetime, UUID and URI parsing.
- Lua runtime and FFI (third_party/luajit, src/lua): operator-supplied Lua and
  FFI code is trusted. Reaching arbitrary Lua or FFI execution from an
  unauthenticated or low-privilege path is a vulnerability.
- Configuration and startup: box.cfg, environment, config files and module
  load paths are operator-controlled and trusted.
- Outbound clients: net.box, http.client and socket. Bugs in parsing
  responses from a malicious server are in scope.

## Trust boundaries

- Anyone who can connect to IPROTO is untrusted until authenticated.
- Replication peers are trusted only after authentication; a malicious or
  compromised peer is an untrusted input source.
- A user with limited grants must not be able to read or modify objects
  outside those grants, or to execute arbitrary Lua or FFI code.
- Local files, environment and configuration are trusted unless a report
  shows how a remote or low-privilege user can control them.
- Operator-supplied Lua modules and FFI code are trusted. Findings that need
  the operator to load malicious code are not security issues.
- Tarantool Enterprise-only code (memcs and some modules) is out of scope.

## Severity guidance

- Critical: pre-auth remote memory corruption or RCE in IPROTO, replication or
  the admin console; authentication bypass; SQL injection that lets an
  unprivileged user access data outside their grants or execute arbitrary
  code.
- High: post-auth remote memory corruption or RCE; privilege escalation; a
  path that gives a low-privilege user arbitrary Lua or FFI execution;
  remotely triggerable persistent data corruption.
- Medium: authenticated denial of service (crash, assertion, unbounded memory
  or CPU) with a small request; information disclosure across users or
  instances; leaks that grow without bound.
- Low: issues requiring operator-level access, local configuration or file
  writes; debug or ASAN-only failures that do not affect a release build;
  resource exhaustion that needs a deliberately huge input.

## Notes for the scanner

- Prefer findings reachable from a normal client connection over test-only or
  debug-only paths.
- Bundled third-party libraries (LuaJIT, OpenSSL, libcurl, ICU, zstd and
  libyaml) are in scope, but note when the fix belongs upstream.
- Existing fuzz harnesses live under test/fuzz; reproducers expressible as an
  IPROTO, SQL or Lua sequence are the most useful.
