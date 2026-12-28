# Threat model — Octra Wallet (`octra-labs/webcli`)

## What this project does and where untrusted input enters

`webcli` is the official C++17 local wallet server (`octra_wallet`, default `127.0.0.1:8420`) and command-line program/wallet tool (`webcli`) for the Octra Network (mainnet and devnet). It manages Ed25519 keys, encrypted wallet files (`data/wallet.oct`), PIN-protected transaction signing, PVAC-HFHE private balances and range/recrypt proofs (`pvac/`), stealth transfers and claims, AML/circle program compilation and deployment, and JSON-RPC communication with Octra nodes.

Untrusted input enters through:

- **Local HTTP API (`main.cpp`, `lib/session_http.hpp`, `lib/api_access.hpp`, `lib/proxy_http.hpp`)**: Any website visited in the user's browser may attempt cross-origin requests, CSRF, DNS rebinding, or header/content-type smuggling against `127.0.0.1:8420`.
- **Untrusted or compromised RPC endpoints (`rpc_client.hpp`, `lib/rpc_io.hpp`, `lib/rpc_state.hpp`, `lib/rpc_gate.hpp`, `lib/rpc_scope.hpp`, `lib/endpoint_policy.hpp`, `lib/public_history.hpp`, `lib/stealth_scan.hpp`)**: Malformed or oversized JSON responses, spoofed network identity/chain ID, malicious stealth outputs, crafted PVAC ciphertexts/proofs, or tampered program/compile responses.
- **Wallet files, imported keys/mnemonics, circle packages, and CLI inputs (`lib/wallet_file.hpp`, `lib/limited_file.cpp`, `lib/program_source_plan.cpp`, `lib/program_package_plan.cpp`, `lib/program_web_package.cpp`, `lib/circle_asset_chunks.hpp`, `lib/circle_input.hpp`, `sanitize.hpp`)**: Crafted files or packages imported by the user or fetched from remote endpoints.
- **Browser UI (`static/`)**: On-chain data (transaction messages, addresses, token metadata, circle payloads, RPC errors) rendered in the browser.

## Components that matter most

Ordered by impact:

1. **Local HTTP access control and origin isolation** (`main.cpp`, `lib/api_access.hpp`, `lib/session_http.hpp`, `lib/pin_guard.hpp`). A cross-origin bypass, DNS-rebinding bypass, session/access-key leak, or PIN check bypass can allow a malicious webpage to steal keys or sign unauthorized transactions.
2. **Key management, wallet encryption, and transaction signing** (`wallet.hpp`, `crypto_utils.hpp`, `lib/wallet_file.hpp`, `lib/tx_signing.hpp`, `lib/tx_builder.hpp`, `lib/bip39_wordlist.hpp`, `lib/randombytes.c`). Weak KDF/cipher usage, nonce reuse, signature malleability, cross-network replay (devnet vs mainnet signature domain), or private key leakage in memory/logs/responses.
3. **PVAC-HFHE and Bulletproofs cryptography (`pvac/`, `lib/pvac_bridge.hpp`, `lib/pvac_key_read.hpp`, `lib/pvac_migration.hpp`, `lib/stealth.hpp`, `lib/stealth_claim.hpp`)**. Memory corruption (buffer overflow, out-of-bounds read/write, integer overflow, use-after-free) when parsing/deserializing ciphertexts, keys, or proofs; cryptographic flaws that leak plaintexts/keys or accept forged proofs.
4. **RPC client, network isolation, and proxy handling** (`rpc_client.hpp`, `lib/known_networks.hpp`, `lib/network_settings.hpp`, `lib/endpoint_policy.hpp`, `lib/proxy_http.hpp`, `lib/rpc_retry.hpp`). SSRF, arbitrary redirects, network-ID confusion, or memory corruption/unbounded allocation on attacker-controlled RPC responses.
5. **Circle/AML package parsing and file I/O** (`lib/program_*.cpp`, `lib/circle_*.hpp`, `lib/limited_file.cpp`, `lib/txcache.hpp`, `lib/tx_journal.hpp`, `sanitize.hpp`). Path traversal, arbitrary file overwrite/read, command injection, or memory corruption.
6. **Web frontend (`static/`)**. DOM XSS or injection that escalates to unauthorized wallet API actions or secret disclosure.

## How to exercise it

- Built binaries live in `/src/octra_wallet` and `/src/webcli`, with shared library `/src/pvac/build/libpvac.so`.
- Rebuild with `OCTRA_SKIP_AUTOSETUP=1 make -j"$(nproc)"` (or with sanitizers by passing `ARCH="-g -fno-omit-frame-pointer -fsanitize=address,undefined"` and linking `-fsanitize=address,undefined`).
- CLI usage: `./webcli --help`.
- Local server mode: `./octra_wallet <port>` binds to `127.0.0.1:<port>` and serves `static/` and `/api/*`; RPC interactions can be tested offline against a local mock HTTP server.
- `pvac/` C/C++ deserialization and cryptographic routines (`pvac/pvac_c_api.cpp`, `pvac/pvac_serialize.hpp`, `pvac/include/pvac/...`) can be exercised directly via standalone C++ harnesses linked against `/src/pvac/build/libpvac.so`.

## How we rate severity

- **Critical**: Remote or cross-origin private key extraction, unauthorized transaction signing, PIN/access-control bypass, memory corruption leading to RCE from RPC/HTTP/file input, or cryptographic break enabling balance theft or forged proofs.
- **High**: Memory corruption (OOB write, UAF, double free, heap/stack overflow) reachable from untrusted RPC/HTTP/ciphertext/package input without demonstrated RCE; cross-network signature replay; stored/DOM XSS escalating to privileged wallet API calls; path traversal leading to arbitrary file overwrite/read.
- **Medium**: Unbounded memory allocation or remote crash (DoS) via malicious RPC response or malformed input; information disclosure of non-secret wallet metadata across origins; weak input validation with constrained impact.
- **Low**: Minor hardening gaps, local-only crashes requiring local file tampering, or non-exploitable hygiene issues.

## Out of scope / leave alone

- Vulnerabilities purely inside unmodified third-party vendor files (`lib/httplib.h`, `lib/json.hpp`, `lib/tweetnacl.c`) unless triggered by misuse in `webcli`.
- Attacks assuming an attacker already has arbitrary code execution or full filesystem read/write as the same local OS user (except cryptographic flaws in the encrypted `data/wallet.oct` format).
- Windows/macOS installer scripts (`setup.bat`, macOS Homebrew paths in `setup.sh`) and minor UI styling issues without security impact.
