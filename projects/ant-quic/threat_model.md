# Threat model

## What this project does and where untrusted input enters
ant-quic is a QUIC transport for peer-to-peer networks. It began as a fork of quinn and adds NAT traversal, address discovery, relaying, peer discovery and post-quantum-only TLS with raw public keys. Every node both accepts and opens connections.

All UDP input is untrusted, including packets with spoofed source addresses. A peer that completes the handshake is still untrusted: anyone can generate a valid key. Peer hints, observed addresses, relay requests and mDNS responses are unverified claims.

## Components that matter most
- Packet, frame and transport parameter parsing
- The connection state machine and stream reassembly
- Raw public key authentication and the binding of a connection to a peer identity
- NAT traversal, address discovery, relay and MASQUE code, which can make a node send traffic to an address that a peer chose
- Address validation tokens and path validation
- `unsafe` code, mostly in platform-specific modules

Code that differs from upstream quinn matters more than code inherited from it.

## How to exercise it
- Run a test with `cargo test --locked --test <name>`, or library tests with `cargo test --locked --lib`.
- Tests that need the internet or Docker cannot pass offline. `tests/disabled` is not maintained.

## How we rate severity
- Critical: remote code execution, private key disclosure, or authentication bypass by a remote peer in a default configuration. This includes impersonating another peer identity.
- High: a remote crash or unbounded memory growth with little traffic, or using a node for large traffic amplification or as an unauthorised open relay.
- Medium: resource exhaustion that needs sustained traffic, or disrupting one connection from off path.
- Low: hardening, and issues limited to diagnostics or example binaries.

## Out of scope
- Trust on first use: the first contact with an unknown key is accepted by design. Applications decide which keys to trust.
- Peers learning each other's network addresses.
- An attacker with local access to the machine.
- Bugs that exist only in dependencies.
