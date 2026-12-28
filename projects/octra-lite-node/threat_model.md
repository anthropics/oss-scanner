# Octra Lite Node Threat Model

## What this project does and where untrusted input enters

`octra-labs/lite_node` (`mainnet` default branch) is the Layer-1 blockchain node implementation for the Octra Network. It combines an OCaml BFT consensus and execution runtime (`bin/`, `lib/`, `node_runtime/`, `net/`, `circle_runtime/`), a C++ PVAC-HFHE confidential-balance and proof engine (`pvac/`, `pvac_ffi/`), a C++ BLS12-381 / Groth16 verifier (`mcl/`, `zk_ffi/`), a patched Irmin/LMDB storage backend (`controls/irmin.patch`, `lib/core/store_*.ml`), an AML smart-program compiler and VM (`lib/vm/`), and a Rust/wasmi WebAssembly Circle runtime (`wasmi/`, `lib/core/circle_wasm_native/`).

Untrusted input enters across these boundaries:
- **P2P network and BFT consensus messages (`net/`, `lib/consensus/`, `node_runtime/consensus_*.ml`):** All unauthenticated and authenticated peer frames, gossiped transactions, block proposals, votes, quorum certificates, evidence reports, catchup bundles, and state-sync manifests/chunks (`lib/bootstrap/`, `node_runtime/state_sync_http.ml`).
- **Public HTTP / JSON-RPC / REST / WebSocket routes (`node_runtime/rpc_*.ml`, `node_runtime/*_rpc.ml`, `lib/core/ws_server.ml`):** Untrusted clients submit public, encrypted, stealth, key-switch, AML program, and Circle WebAssembly transactions, as well as read/proof/history/asset/batch queries.
- **On-chain transactions, proofs, and program payloads (`lib/core/transaction.ml`, `lib/core/tx_*.ml`, `pvac/`, `pvac_ffi/`, `zk_ffi/`, `lib/vm/`, `wasmi/`, `lib/core/circle_wasm_native/`):** Arbitrary user-supplied ciphertexts, zero proofs, range proofs, Groth16 proofs, AML source/bytecode, and WebAssembly Circle modules.
- **Consensus trust assumption:** Standard BFT safety holds as long as strictly fewer than one-third of active validator stake is Byzantine. Any violation of finality, balance conservation, or validator-set governance achievable by a non-validator or a coalition below one-third of active stake is in scope.

## Components that matter most / least

**Highest priority (in scope):**
1. **Cryptographic soundness and balance conservation:** `pvac/`, `pvac_ffi/`, `zk_ffi/`, `crypto_guard/`, `bin/octra_pvac_worker.ml`, `lib/core/private_*.ml`, `lib/core/pvac_*.ml`, `lib/core/tx_signature.ml`, `lib/supply/`. Any flaw allowing unauthorized minting, balance inflation, invalid proof acceptance, signature forgery, or cross-key/cross-epoch replay.
2. **BFT consensus safety, liveness, and validator-set governance:** `lib/consensus/`, `node_runtime/consensus_*.ml`, `node_runtime/set_*.ml`, `lib/core/validator_*.ml`, `lib/commit_step/`, `lib/core/epoch_exec.ml`. Conflicting finalized blocks, deterministic state-root divergence across honest nodes, minority validator-set takeover, or sustained leader/consensus stalls.
3. **VM, Circle WebAssembly sandbox, and native FFI memory safety:** `wasmi/`, `lib/core/circle_wasm_native/`, `lib/core/circle_wasm_native_stubs.c`, `lib/vm/`, `circle_runtime/`, `lib/compile_guard/`, `pvac_ffi/pvac_stubs.cpp`, `zk_ffi/zk_stubs.cpp`. Memory corruption (OOB read/write, UAF, FFI lifetime errors), sandbox escapes, metering/fee bypasses, or unbounded compilation/execution stalls.
4. **State sync, storage integrity, and P2P/RPC availability:** `lib/bootstrap/`, `controls/irmin.patch`, `lib/core/store_*.ml`, `net/`, `node_runtime/rpc_*.ml`, `node_runtime/*_rpc.ml`. Unbounded memory/disk growth, event-loop holds blocking consensus, crash-recovery corruption, or state-sync verification bypasses.

**Lower priority / out of scope:**
- Operator shell scripts (`controls/*.sh`, `controls/lib/*.py`) requiring root or local operator control, unless remotely reachable via node inputs.
- Local compromise of the validator private key (`wallet.json`), local filesystem, or operator environment config (`node.env`).
- Non-mainnet or explicitly disabled dev/test-only roles and environment flags (for example, `Single` consensus mode or `OCTRA_PVAC_MIGRATION_ROOT`, which mainnet startup refuses) unless reachable under active `octra-mainnet` defaults.
- Formal Coq proof files (`formal/`) and test-only harness files (`test/`).

## How to exercise it

- Source checkout is at `/src` (`mainnet` branch).
- Prebuilt release executables live in `/src/_build/default/bin/`: `octra_node.exe`, `octra_pvac_worker.exe`, `octra_state_sync_client.exe`, `octra_state_sync_manifest.exe`, `bft_control_tx.exe`, `vote_floor.exe`, `check_store.exe`, and `proof_points.img`.
- Always invoke `dune` through the patched Irmin wrapper so the offline `irmin`/`irmin-pack`/`index` prefix is on `OCAMLPATH`:
  `opam exec --switch /src/runtime_data/toolchains/ocaml -- python3 /src/controls/lib/gc_build.py -- dune build --root /src <target>`
- Native OCaml/C++ tests live under `/src/test/` (see `/src/test/dune`). Run individual tests with `dune build --root /src test/<name>.exe` followed by running `/src/_build/default/test/<name>.exe`.
- Rust/wasmi host unit tests run offline via:
  `cargo test --offline --locked --lib --manifest-path /src/lib/core/circle_wasm_native/Cargo.toml --target-dir /src/_cargo_target/circle_wasm_test`
- Multi-node or single-node scenarios can be exercised offline on loopback ports without external network access.

## How you rate severity

Severity aligns with Octra Labs' security policy (`https://github.com/octra-labs/.github/blob/main/SECURITY.md`):
- **Critical:** Unauthorized OCT minting or theft, cryptographic proof/signature forgery, remote code execution or host memory corruption in `octra_node.exe` / `octra_pvac_worker.exe` reachable from untrusted network/RPC input, conflicting finalized blocks under `< 1/3` Byzantine stake, or minority takeover of the active validator set.
- **High:** Remote crash or sustained consensus/main-loop stall affecting mainnet validators from unauthenticated or low-cost input, state-root divergence halting honest nodes, state-sync acceptance of invalid state, VM/Circle metering bypass enabling severe free resource exhaustion, or cross-frame/sandbox integrity break in `wasmi` / FFI.
- **Medium:** Bounded single-node or RPC availability degradation, non-fatal mempool/gossip/peer-slot degradation, limited fee/accounting discrepancies without unbounded inflation, or defects requiring a seated validator or restrictive preconditions.
- **Low:** Non-default configuration weaknesses, minor edge-case validation gaps with negligible operational impact, or hardening improvements.

## Anything to leave alone

- Evaluate reachability and defaults against the active `mainnet` branch (`octra-mainnet` config profile in `config/network.env`).
- Do not report defects that require controlling `>= 1/3` of validator stake for liveness or `>= 2/3` for safety, or that require modifying the local LMDB/Irmin database on disk without a remote trigger.
- For resource-exhaustion findings, measure against the optimized release build in `/src/_build/default/bin/` and account for existing admission, byte, OU, turn-time, and per-peer limits.
- Do not require external mainnet/devnet connectivity; reproduce strictly offline inside the container.
