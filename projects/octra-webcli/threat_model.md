# Octra WebCLI Threat Model

## What this project does and where untrusted input enters

`octra-labs/webcli` is the official local wallet server, browser UI, and program/circle CLI (`octra_wallet` / `webcli`) for the Octra Layer-1 blockchain network (`mainnet` and `devnet`). It manages encrypted Ed25519 and PVAC-HFHE private keys (`data/wallet.oct`), constructs and signs public/private/stealth transactions, verifies and decrypts encrypted balances and stealth claims, packages and deploys AML/WASM programs and circles, and serves a local browser UI (`127.0.0.1:8420`).

Untrusted input enters across these boundaries:
- **Remote RPC nodes, bridge/circle endpoints, and on-chain data:** JSON-RPC responses, transaction histories, encrypted balances, stealth outputs, circle assets, receipts, and metadata (`rpc_client.hpp`, `lib/rpc_*.hpp`, `lib/pvac_*.hpp`, `lib/stealth*.hpp`, `lib/circle_*.hpp`, `pvac/pvac_serialize.hpp`, `pvac/pvac_c_api.cpp`). A compromised or malicious RPC peer or arbitrary on-chain sender can craft malformed JSON, oversized payloads, invalid cryptographic encodings, or hostile HTML/JS strings.
- **Browser and local HTTP boundary (`127.0.0.1:8420`):** Any website open in the user's browser may attempt cross-origin requests, DNS rebinding, CSRF, or clickjacking against the local HTTP server (`main.cpp`, `lib/session_http.hpp`, `lib/api_access.hpp`, `lib/proxy_http.hpp`, `lib/endpoint_policy.hpp`, `static/*.js`, `static/*.html`).
- **On-chain assets rendered in the browser UI:** Public/scoped circle assets, token metadata, transaction memos/messages, and RPC error strings displayed in `static/*.js` and `static/*.html` must not allow script execution or DOM injection into the wallet origin.
- **Untrusted program/package files and CLI inputs:** Local `.aml` / `.wasm` / bundle files passed to `./webcli` (`lib/program_*.cpp`, `lib/limited_file.cpp`, `lib/circle_deploy.hpp`).

## Components that matter most / least

**Highest priority (in scope):**
1. **Key management, wallet encryption, and transaction signing:** `wallet.hpp`, `crypto_utils.hpp`, `lib/wallet_file.hpp`, `lib/wallet_change.hpp`, `lib/pin_guard.hpp`, `lib/tx_builder.hpp`, `lib/tx_signing.hpp`, `lib/tx_journal.hpp`, `lib/pvac_key_read.hpp`, `lib/pvac_migration.hpp`.
2. **Local HTTP server authentication, session isolation, and origin/CORS/host checks:** `main.cpp`, `lib/session_http.hpp`, `lib/api_access.hpp`, `lib/endpoint_policy.hpp`, `lib/proxy_http.hpp`, `lib/circle_relay.hpp`.
3. **PVAC-HFHE serialization, cryptographic operations, and stealth claims:** `pvac/pvac_c_api.cpp`, `pvac/pvac_serialize.hpp`, `pvac/include/pvac/**`, `lib/pvac_bridge.hpp`, `lib/stealth.hpp`, `lib/stealth_claim.hpp`, `lib/stealth_scan.hpp`, `lib/circle_hfhe_receipt.hpp`.
4. **Browser frontend XSS / injection / signing-intent confusion:** `static/*.js`, `static/*.html`, `sanitize.hpp`, `lib/asset_mime.hpp`, `lib/json_shape.hpp`.
5. **CLI and file-size/path boundaries:** `lib/program_*.cpp`, `lib/limited_file.cpp`, `lib/circle_asset_chunks.hpp`.

**Lower priority / out of scope:**
- Vendor libraries (`lib/httplib.h`, `lib/json.hpp`, `lib/tweetnacl.c`) unless a defect arises specifically from how `webcli` configures or calls them.
- Local physical or root compromise on a host where the adversary already possesses both `data/wallet.oct` and the user's PIN.
- Cosmetic UI bugs, minor formatting glitches, or intentional error exits on invalid local CLI arguments that fail safe without corruption or secret exposure.

## How to exercise it

- Standard build with debug symbols is at `/src/octra_wallet` and `/src/webcli` (linking `/src/pvac/build/libpvac.so`).
- ASan+UBSan instrumented build is at `/src/build_asan/octra_wallet` (linking `/src/build_asan/pvac/libpvac.so`).
- CLI help and offline packaging/planning subcommands can be exercised via `/src/webcli --help`.
- The local HTTP server can be started offline on a loopback port against a local mock Python HTTP RPC server to test session auth, Host/Origin validation, RPC response handling, PVAC deserialization, and static UI rendering.
- `libpvac.so` (`pvac/pvac_c_api.h`) and header-only parsers (`pvac/pvac_serialize.hpp`, `lib/*.hpp`) can be driven directly with small C++ harness programs compiled with `g++` or `clang++`.

## How you rate severity

Severity aligns with Octra Labs' security policy (`https://github.com/octra-labs/.github/blob/main/SECURITY.md`):
- **Critical:** Remote or cross-origin private-key exfiltration, unauthorized transaction signing or recipient/amount tampering without user approval, remote code execution, or cryptographic verification/encryption flaw enabling direct theft or forgery of funds.
- **High:** Local HTTP auth/session/PIN bypass reachable from an untrusted web origin (CSRF, DNS rebinding, missing Origin/Host validation), stored/reflected XSS in the wallet UI origin, memory corruption (OOB write, UAF, heap overflow) triggered by untrusted RPC/on-chain/HTTP input, or privacy key/plaintext leakage from encrypted or stealth balances.
- **Medium:** Bounded client-side crash or hang from untrusted RPC/on-chain data, stealth/retry state corruption causing stuck or misrouted user transactions, file-size/path-check bypass on untrusted bundles, or partial sensitive metadata disclosure.
- **Low:** Hardening gaps requiring non-default configuration or unlikely local preconditions, minor information leakage, or defense-in-depth weaknesses without a direct exploit path.

## Anything to leave alone

- Do not report missing HTTPS on `127.0.0.1` loopback transport by itself (the server intentionally binds to loopback for local desktop browser access); cross-origin, Host-header, token, or XSS weaknesses on loopback remain fully in scope.
- Do not report that `octra_wallet` cannot coordinate concurrent claims across two separate wallet processes using the same key (documented as intentional behavior in `README.md`).
- Do not require live mainnet or devnet connectivity; reproduce against offline harnesses or a local loopback mock RPC server.
