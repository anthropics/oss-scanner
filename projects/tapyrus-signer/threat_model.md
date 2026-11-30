# Tapyrus Signer threat model

Tapyrus Signer is the federation that signs Tapyrus blocks. Each member runs `tapyrus-signerd`, which talks to its own
Tapyrus Core node over JSON-RPC and to the other members over Redis pub/sub. A round-robin master proposes a block;
members exchange `Blockvss`, `Blockparticipants` and `Blocksig` messages and combine them into a Schnorr threshold
signature, the block's proof. `tapyrus-setup` is the offline tool for keys, node VSSs and the genesis signature. See
`doc/`.

## Who is trusted

| Source | Trust |
| --- | --- |
| Anyone who can publish to Redis | Untrusted. Messages are not signed, so any publisher can claim any `sender_id` |
| Federation members, fewer than the threshold | Untrusted: may send bad shares, equivocate as master, withhold or collude |
| A quorum of members | Trusted: it can sign anything by design |
| `federations.toml`, including edits picked up while running | Untrusted: its parsing, signature checks and reloads must hold |
| The Tapyrus Core node: RPC responses, and files the signer reads from it such as the RPC cookie | Untrusted |
| Other members' VSSs and signatures given to `tapyrus-setup` | Untrusted |
| `tapyrus-signer.toml` and the signer's own process | Trusted |

Missing message authentication is known: report it once, then report what spoofed or crafted messages achieve,
including what they make a signer send to its node (`testproposedblock`, `submitblock`).

## Severity

- Critical: with fewer than the threshold, forging a block signature, or signing a block or xfield change the
  federation did not agree on; learning another member's secret share or the aggregate secret; remote code execution;
  halting block production permanently.
- High: a Redis message that crashes or stalls signers until they are restarted (a broadcast reaches all of them);
  memory corruption; leaking key material to a member.
- Medium: halting block production for a few rounds; resource exhaustion.
- Low: hard to exploit or minor impact.

A panic reachable from a Redis message, an RPC response, `federations.toml` or `tapyrus-setup` input is a crash. Rate by
impact and state what the attacker controls. Not vulnerabilities: anything needing a quorum; a round that fails and
recovers at the next one. Focus on Medium and above.

## Evidence required

Each report needs a reproducer: a unit test with `MockRpc` and the builders in `src/tests/helper`, a test against the
node in this image, or `tapyrus-signerd` processes on a local Redis. Give one root cause per report, with a minimal
patch and a test that fails before it and passes after.

## Scope

In scope: `tapyrus-signerd` and `tapyrus-setup`. `curv` and `secp256k1` count when the signer reaches them with
attacker input. Out of scope: `tests/`, `docker/`, `contrib/`, `snap/`.

## Build

`/src/target/release` holds both binaries and the test binaries, built with Rust 1.82 with debug info. The build edited
the two clap `.version()` calls to add `+oss-scanner-build`; that edit is not upstream, so do not report it or include it
in patches. `redis-server` is installed but not running; `net::test::redis_connection_test` hangs even with it, because
it sends as the signer it listens as. Use at most two parallel jobs.

A Tapyrus Core v0.7.2 node is installed with a dev-mode datadir at `/opt/tapyrusd`: RPC on `127.0.0.1:12381` as
`user`/`pass`, which the `#[ignore]`d tests in `rpc.rs` expect. Its genesis key is in `/opt/tapyrusd/signblock.key`;
pass it to `generatetoaddress` to make signed blocks.

```sh
redis-server --daemonize yes
tapyrusd -datadir=/opt/tapyrusd -daemon
cargo test --locked --release --lib -- --test-threads=2
cargo test --locked --release --lib rpc::tests -- --ignored
```
