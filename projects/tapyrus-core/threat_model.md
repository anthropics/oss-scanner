# Tapyrus Core threat model

Tapyrus Core is a full node derived from Bitcoin Core. Where it differs:

- No proof of work. A block is valid only with a Schnorr threshold signature (`proof`) from the federation of
  tapyrus-signer nodes, checked against the current aggregate public key.
- The header's `xfield` can change the aggregate public key or the maximum block size from a given height.
- Colored coins (`OP_COLOR`, CP2PKH, CP2SH), `OP_CHECKDATASIG`, Schnorr signatures in scripts, and
  malleability-fixed transaction ids. See `doc/tapyrus/`.

## Who is trusted

| Source | Trust |
| --- | --- |
| P2P peers, relayed transactions | Untrusted |
| Headers and blocks without a valid proof | Untrusted, and free to make: there is no proof of work |
| Blocks and xfield changes with a valid federation proof | Trusted: a failure only a signed block triggers is a bug |
| HTTP before RPC authentication | Untrusted; REST is off by default |
| Authenticated RPC clients, including tapyrus-signer | Trusted |
| Transactions and PSTTs given to the wallet | Untrusted for funds safety |
| The node's data files: genesis file, block and undo files, chainstate, block index and xfield history, `mempool.dat`, `peers.dat`, `banlist.dat`, `fee_estimates.dat` | Untrusted: a crafted or corrupted file must be rejected or handled without a crash, memory corruption, code execution or a wrong chain |
| Wallet files | Untrusted for parsing: a crafted file must not crash the node or corrupt memory. Keys, addresses and transactions it holds are the wallet's by definition |
| `tapyrus.conf` | Untrusted for parsing only. What any option does is intended, including running commands (`-blocknotify`, `-walletnotify`, `-alertnotify`), exposing RPC, or choosing peers and proxies |

Report against the default configuration. BIP37 bloom filters are on by default and in scope.

## Severity

- Critical: inflation of TPC or tokens, theft through consensus, a permanent chain split, accepting a block or xfield
  change without a valid proof, remote code execution.
- High: in the default configuration, a peer crashes or stalls the node, or corrupts memory; the wallet leaks keys or
  signs what the user did not approve.
- Medium: resource exhaustion (a message costing seconds of CPU or over 1 GiB of memory, or unbounded growth), and
  failures in non-default features.
- Low: hard to exploit or minor impact.

`assert` is always on (`NDEBUG` builds are refused), so a reachable one is a remote crash. Rate a finding that needs a
crafted file by its impact, and state which file and who could plant it. Not vulnerabilities: anything needing the
federation's key, or input past the 4 MB message limit; `tapyrus-cli` behaviour; output only the operator sees. Focus
on Medium and above; send Low only with a working reproducer.

## Evidence required

A dev-mode functional test that reproduces the bug against this build, with a passing control run; a unit test only
when a functional test cannot reach the code. State what the attacker needs. One root cause per report, with a minimal
patch and a test that fails before it and passes after.

## Scope

In scope: `tapyrusd`, `tapyrus-cli` and the wallet. Prioritise code unauthenticated peers reach, and block proof and
header checks, xfield parsing and history, colored coins, `OP_CHECKDATASIG` and Schnorr verification. `src/secp256k1`
counts when Tapyrus Core reaches it. Out of scope: `test/`, `src/test/`, `src/bench/`, `contrib/`, `depends/`, and the
utilities not built here.

## Build

`/src/build` is built against `depends/` with RelWithDebInfo (`-O2 -g`), with the wallet and ZMQ and without the GUI or
utilities; its version reads `v<version>-oss-scanner-build`. `test_runner.py` runs nothing without the utilities, so
start functional tests directly. Use dev-mode nodes only, and at most two parallel jobs.

```sh
ctest --test-dir /src/build --output-on-failure -j2 --timeout 300
cd /src/test/functional && python3 feature_federation_management.py
```
