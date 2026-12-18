# Threat model: scylla-driver (ScyllaDB Python driver)

## What this project does and where untrusted input enters
scylla-driver is the Python client for ScyllaDB and Apache Cassandra (package `cassandra`). It speaks the CQL
native protocol over TCP or TLS, keeps connection pools per host and per shard, and decodes result sets,
schema metadata and server events. Hot paths are compiled with Cython (`cassandra/*.pyx`), and there are C
extensions for the libev reactor (`cassandra/io/libevwrapper.c`) and Murmur3 hashing (`cassandra/cmurmur3.c`).

Untrusted input enters from:
- **The network**: every byte a server, or anyone between the client and the server without TLS, sends on a
  CQL connection: frames, compressed (LZ4, Snappy) and segmented frames, result rows, metadata, events,
  error bodies, `SUPPORTED` options (including the Scylla sharding and tablets extensions) and auth challenges.
- **Query parameters and values** the application passes in from its own users: bound values encoded by
  `cassandra/encoder.py`, `cqltypes.py` and `marshal.py`, and values in `cqlengine` models and filters.
- **A cloud secure connect bundle** (zip) and its `config.json`, if the application lets a user supply one.

Trusted: the application's code, its cluster configuration and policies, its schema, and its TLS settings.

## Components that matter most
1. **Response decoding**: `cassandra/protocol.py`, `cassandra/cqltypes.py`, `cassandra/marshal.py`, and the
   Cython modules `deserializers.pyx`, `row_parser.pyx`, `obj_parser.pyx`, `parsing.pyx`, `cython_marshal.pyx`,
   `bytesio.pyx`, `ioutils.pyx`, `numpy_parser.pyx`, `cython_lz4.pyx`, `segment.py`. Of interest: length or
   count fields trusted without bounds checks, out-of-bounds reads in Cython or C, unbounded recursion on
   nested collection, tuple or UDT types, and allocations driven by a server-supplied size.
2. **C code**: `cassandra/io/libevwrapper.c` and `cassandra/cmurmur3.c`. Memory safety is in scope.
3. **Query building**: `cassandra/encoder.py` (client-side literal binding with `%s` parameters) and
   `cassandra/cqlengine/` (statements, query sets, functions). Of interest: a user-supplied value that
   escapes its literal and changes the CQL statement.
4. **TLS and authentication**: `cassandra/connection.py`, `cassandra/auth.py`, `ssl_session_cache.py`,
   `cassandra/datastax/cloud/`. Of interest: hostname or certificate checks skipped against the documented
   settings, credentials sent before TLS is established or to the wrong host, and zip-slip in the secure
   connect bundle extraction.
5. **Routing**: `shard_info.py`, `c_shard_info.pyx`, `tablets.py`, `policies.py`, `client_routes.py`. Of
   interest: server-supplied routing data that crashes the client or sends traffic to a host the
   application did not configure.

## How to exercise it
- The unit suite is `pytest tests/unit` from `/src`. The image builds the Cython and C extensions in place,
  with debug info.
- A malicious server is easiest to model with the protocol classes directly: build a frame body and decode it
  with `cassandra.protocol.ProtocolHandler.decode_message`, or feed bytes to the Cython row parsers. The tests
  under `tests/unit/cython/` and `tests/unit/test_protocol.py` show how.
- Integration tests (`tests/integration/`) need a live cluster and do not run in this image.

## How we rate severity
- **Critical**: memory corruption in the C or Cython code reachable from bytes a server sends, or code
  execution from a server response or a secure connect bundle.
- **High**: CQL injection through a bound value or a cqlengine filter value; TLS verification skipped when
  it is configured on; credentials sent to an unintended host or in clear text when TLS is configured.
- **Medium**: a server response that crashes the client process or hangs a connection pool; a small
  response that makes the client allocate memory far out of proportion to its size.
- **Low**: a server response that raises an unexpected Python exception, or other robustness issues.

## Anything to leave alone
- A malicious server is expected to be able to return wrong data; only memory safety, crashes, resource
  exhaustion and effects outside the result set are in scope from that position.
- Settings the application chooses that weaken security (TLS off, `check_hostname=False`, plain-text auth).
- `benchmarks/`, `docs/`, `examples/`, `tests/` and the release scripts under `scripts/`.
- Vulnerabilities in third-party libraries (`lz4`, `cryptography`, `geomet`, libev) unless the driver uses
  them unsafely.
