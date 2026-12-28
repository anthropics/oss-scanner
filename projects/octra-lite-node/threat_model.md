# Threat model — Octra Lite Node (`octra-labs/lite_node`)

## What this project does and where untrusted input enters

`lite_node` is the core validator and observer node implementation for the Octra Network (OCaml 4.14.2, with C++17 cryptographic FFI in `pvac_ffi/`, `pvac/`, `zk_ffi/`, and `mcl/`, plus a Rust WebAssembly host in `lib/core/circle_wasm_native/` and `wasmi/`). It executes BFT consensus, epoch state transitions, Ed25519/PVAC-HFHE/stealth transactions, Groth16 BN254 ZK proof verification, AML and WASM circle smart programs, P2P gossip, HTTP/JSON-RPC/REST/gRPC/WebSocket APIs, and state synchronization over Irmin-pack and LMDB storage.

Untrusted input enters through:

- **P2P and consensus wire protocols (`net/`, `lib/consensus/c_codec.ml`, `node_runtime/p2p_*.ml`, `node_runtime/consensus_*.ml`)**: Any remote peer can connect, send arbitrary handshakes, framed messages, gossiped transactions, BFT proposals, votes, quorum certificates, catchup requests, and peer advertisements.
- **Public HTTP / JSON-RPC / REST / gRPC / WebSocket endpoints (`node_runtime/node_rpc_server.ml`, `node_runtime/rpc_*.ml`, `node_runtime/node_rest_facade.ml`, `node_runtime/submit_rpc.ml`, `node_runtime/program_*_rpc.ml`, `node_runtime/grpc/`, `lib/core/ws_server.ml`)**: Arbitrary external clients submit public, private (PVAC-HFHE), stealth, staking/control, and program-deployment/execution transactions and read queries.
- **State sync and snapshots (`lib/bootstrap/`, `node_runtime/state_sync_http.ml`, `bin/octra_state_sync_client.exe`)**: Synced manifests, checkpoints, epoch bundles, and archive chunks may come from untrusted or Byzantine peers/mirrors.
- **Smart programs and cryptographic payloads (`lib/vm/`, `circle_runtime/`, `lib/core/circle_wasm_native/`, `pvac_ffi/`, `pvac/`, `zk_ffi/`)**: User-submitted AML source/bytecode, WASM modules, PVAC ciphertexts/range/recrypt proofs, stealth claims, and BN254 Groth16 proofs.

## Components that matter most

Ordered by damage if a component is wrong:

1. **Consensus and validator set transitions (`lib/consensus/`, `node_runtime/consensus_*.ml`, `node_runtime/set_*.ml`, `node_runtime/ready_*.ml`, `lib/commit_step/`)**: Safety breaks (conflicting finalized epochs, invalid quorum certificate acceptance, equivocation bypass, weight/quorum miscalculation), liveness halts, or consensus splits between honest nodes.
2. **State transition, supply accounting, and transaction validation (`lib/core/`, `lib/supply/`, `lib/issue/`, `node_runtime/consensus_epoch_*.ml`, `node_runtime/p2p_tx_admit.ml`)**: Unauthorized minting/inflation, double-spending (public, private, or stealth outputs), fee/nonce/signature/domain-separation bypasses, or non-deterministic execution across nodes.
3. **Cryptographic FFI and signature verification (`pvac_ffi/`, `pvac/`, `zk_ffi/`, `crypto_guard/`, `bin/octra_pvac_worker.ml`)**: Forged PVAC-HFHE range/recrypt proofs, forged Groth16 BN254 proofs, Ed25519 malleability/validation flaws, or C/C++ memory corruption (buffer overflow, OOB read/write, UAF, integer overflow) triggered by untrusted transaction/proof bytes.
4. **AML VM and WASM circle execution sandbox (`lib/vm/`, `circle_runtime/`, `lib/core/circle_wasm_native/`, `wasmi/`)**: Sandbox escape, host-function authorization bypass, gas/OU/memory metering bypass, non-determinism across nodes, or Rust/C FFI memory corruption.
5. **P2P networking, framing, and RPC DoS/bounds enforcement (`net/`, `node_runtime/rpc_http.ml`, `node_runtime/rpc_response_limit.ml`, `net/json_depth.ml`, `net/p2p_frame_budget.ml`)**: Unbounded memory allocation, parser crashes, file-descriptor exhaustion, or remote node crash from unauthenticated peers/clients.
6. **State sync verification and storage integrity (`lib/bootstrap/`, `controls/irmin.patch`, `controls/index.patch`, `node_runtime/consensus_finality_journal*.ml`)**: Accepting unverified state roots/checkpoints or corrupting persisted chain state on crafted sync data.

## How to exercise it

- Built release binaries live under `/src/_build/default/bin/` (`octra_node.exe`, `octra_pvac_worker.exe`, `octra_state_sync_client.exe`, `octra_state_sync_manifest.exe`, `bft_control_tx.exe`, `vote_floor.exe`, `check_store.exe`, `proof_points.img`).
- All `dune` builds and tests must run through `gc_build.py` (which sets `OCAMLPATH` to the prebuilt patched Irmin/Index prefix offline):
  - Rebuild binaries: `python3 controls/lib/gc_build.py -- dune build --root . --profile release bin/octra_node.exe`
  - Run individual tests in `test/` (see `controls/check.sh` for the full target list), e.g.:
    `python3 controls/lib/gc_build.py -- dune build --root . --profile release @test/runtest-test_tx_rule @test/runtest-test_proposal @test/runtest-test_weighted_bft @test/runtest-test_zk_ffi`
  - Run structural/Python gates: `sh controls/check.sh --systemd`
- `CARGO_NET_OFFLINE=true` and cached crates in `/usr/local/cargo` allow offline rebuilds of `lib/core/circle_wasm_native/`.

## How we rate severity

Aligned with `octra-labs/.github/SECURITY.md` (focusing on reachable, protocol-level issues that do not require user action):

- **Critical**: Consensus safety break (conflicting finality / forged QC), unauthorized minting or double-spend, theft of funds, forged PVAC/ZK/Ed25519 proof accepted as valid, WASM/AML sandbox escape, or remote code execution via P2P/RPC/FFI.
- **High**: Network-wide consensus liveness halt or deterministic chain split triggered by an unauthenticated/Byzantine input; memory corruption in C++/Rust FFI (`pvac_ffi`, `zk_ffi`, `circle_wasm_native`, `socket_stubs.c`) reachable from untrusted wire/RPC/transaction input; state-sync verification bypass.
- **Medium**: Single-node remote crash or resource exhaustion (OOM, CPU spin, FD exhaustion) from untrusted P2P or public RPC traffic; minor authorization or rate-limit bypasses on RPC/P2P boundaries.
- **Low**: Hardening gaps, non-reachable edge cases, or issues requiring privileged local operator access.

## Out of scope / leave alone

- Formal verification files under `formal/` (Coq/Rocq is intentionally omitted from the scanner image to stay within build budgets).
- Operator deployment scripts (`controls/install.sh`, `controls/systemd/`, `controls/update.sh`) unless there is a clear remotely reachable vulnerability.
- Unmodified upstream `mcl/` tests/benchmarks and `programs/examples/` demo contracts unless demonstrating a bug in the node runtime/VM itself.
- Attacks requiring an attacker who already has root/operator filesystem access to the validator's private keys or local `node.env`.
