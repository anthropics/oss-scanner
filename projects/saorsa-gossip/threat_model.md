# Threat model

## What this project does and where untrusted input enters
saorsa-gossip is a gossip overlay: membership (HyParView and SWIM), pub/sub (Plumtree), presence, rendezvous and CRDT sync over ant-quic.

Every byte from another peer is untrusted. Peers authenticate with ML-DSA-65 keys, but anyone can generate a key, so an attacker can run many valid peers. Relaying peers can drop, delay, replay and reorder messages.

## Components that matter most
- `crates/pubsub`: message decoding, signature checks, caches, and the IHAVE, IWANT and control-batch paths
- `crates/membership`: view changes that a hostile peer can influence
- `crates/transport`, `crates/identity` and `crates/types`: wire formats and peer identity
- `crates/crdt-sync`: merging deltas from other peers
- `crates/presence`, `crates/rendezvous` and `crates/coordinator`: signed records and their expiry
- `crates/groups`: wrapper over saorsa-mls

## How to exercise it
- Run `cargo test -p <crate> --all-features`.
- `fuzz/` has a target for message header decoding. It needs nightly Rust.

## How we rate severity
- Critical: remote code execution, private key disclosure, or authentication bypass by a remote peer in a default configuration. This includes delivering a message as signed by a key that did not sign it.
- High: a remote crash or unbounded memory growth with little traffic, one message causing a network-wide amplification loop, or a few peers isolating a node from the overlay.
- Medium: resource exhaustion that needs sustained traffic, or slowing delivery on a topic.
- Low: hardening.

## Out of scope
- Traffic analysis: peers can see topic identifiers, sizes and timing.
- Attacks that need a majority of a node's peers to be hostile.
- `test-support/` and code behind test features.
- Bugs that exist only in dependencies.
