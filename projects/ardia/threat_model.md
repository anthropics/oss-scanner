# Threat model

## What this project does and where untrusted input enters

Ardia is a cross-platform Chromium-based desktop web browser (GPUI/Rust app in `crates/`, custom Chromium/ArdiaCore C++ patches and host code in `engine/`, shared cryptographic/sync/import/update Rust cores in `packages/core-rs/`, TypeScript packages in `packages/`, native iOS/Android apps in `apps/iphone/` and `apps/android/`, and supporting web/backend services in `apps/` and `infra/`).

Ardia holds user cookies, saved credentials, browsing history, profiles, and synced state. Untrusted or partially trusted input enters through:

1. **Web content and renderer/page boundaries** (`engine/`, `crates/ardia-engine/`, `crates/ardia-engine-ipc/`, `crates/ardia-content-rules/`, `crates/ardia-app/src/page_*`, `crates/ardia-webkit/`): arbitrary websites, page scripts, downloads, navigation redirects, URLs/custom schemes, permission prompts, content-blocker / hide-element rules, and cross-origin / private-window boundaries.
2. **Plugin V3 host and sandboxing** (`crates/ardia-app/src/plugins/v3/`): third-party plugins have manifest-declared permissions (network, storage, UI, page access, external programs) and must not escape their declared capability boundaries, read arbitrary files outside their staging/plugin directory, bypass user approval, or run arbitrary code/commands without permission.
3. **Local program control socket and CLI boundary** (`crates/ardia-app/src/control_*`, `crates/ardia-app/src/program_control.rs`, `crates/ardia-app/src/ipc/`): local processes talking to Ardia's control socket must authenticate with the per-install token and peer-approval gate, respect private-window restrictions, and never allow unauthorized web pages or unapproved callers to drive the browser.
4. **End-to-end encrypted sync and storage** (`packages/core-rs/crates/ardia-crypto/`, `packages/core-rs/crates/ardia-sync-core/`, `crates/ardia-sync/`, `crates/ardia-sync-merge/`, `crates/ardia-sync-protocol/`, `crates/ardia-storage/`, `crates/ardia-fs/`): synced folders / Google Drive envelopes are untrusted transport; tampering, replay, path traversal, or malformed envelopes must never corrupt local files outside the profile or bypass AEAD authentication.
5. **Updater and release verification** (`packages/core-rs/crates/ardia-update-core/`, `crates/ardia-app/src/updater*`, `scripts/linux/ardia-update`): update feeds, signatures, archive extraction, and HTTPS-only feed checks must prevent downgrade, signature bypass, or arbitrary file write.
6. **Browser importers and OS link handoff** (`crates/ardia-import-readers/`, `packages/core-rs/crates/ardia-import-core/`, `crates/ardia-app/src/import*`, OS URL/file open handlers): untrusted local files, bookmarks/HTML/JSON/SQLite imports, and external URLs passed from other apps.
7. **Backend services and site** (`apps/site/`, `apps/vault/`, `apps/bot/`, `infra/`): public HTTP endpoints, webhook handlers, and telemetry/feedback ingestion.

See `apps/browser/src/boundaries.json` for the repository's exhaustive inventory of trust boundaries and guards, and `SECURITY.md` for our public security policy.

## Components that matter most / least

- **Highest priority:**
  - `crates/ardia-app/` (especially `plugins/v3/`, `control_ops/`, `control_doorbell/`, `control_peer/`, `program_control.rs`, `updater*`, `live/`, `page_*`, `content_blocker*`)
  - `packages/core-rs/crates/{ardia-crypto,ardia-sync-core,ardia-update-core,ardia-import-core}/`
  - `crates/{ardia-content-rules,ardia-sync,ardia-sync-protocol,ardia-sync-merge,ardia-engine,ardia-engine-ipc,ardia-fs,ardia-storage,ardia-profile,ardia-import-readers}/`
  - `engine/patches/`, `engine/ardiacore/`, `engine/ardiacore-desktop/`, `engine/ardiacore-linux/`
  - `apps/vault/` and `infra/feedback/`
- **Lower priority (still in scope if exploitable):**
  - `crates/ardia-ui/`, `crates/ardia-theme/`, `crates/ardia-state/` (unless they cause security-boundary confusion, e.g. private vs normal window/profile mixup, spoofing the URL bar / security indicator, or persisting private browsing data to disk)
  - `apps/iphone/` and `apps/android/` (audited statically in this Linux container)
- **Out of scope / third-party:**
  - `third_party/gpui/` upstream GPUI internals unless the bug is in Ardia's own integration or causes a real exploitable vulnerability in Ardia.
  - Upstream Chromium vulnerabilities that affect Chrome identically (unless Ardia's patches in `engine/` introduce the bug or break a Chromium security mitigation).
  - Test harnesses, benchmarks, and dev-only scripts (`scripts/agent/`, `crates/ardia-test-features/`, `crates/ardia-dev-dylib/`).

## How to exercise it

- Rust unit and integration tests for all Linux desktop crates are pre-built offline in `/src`:
  - `cargo test --locked --manifest-path packages/core-rs/Cargo.toml --workspace`
  - `cargo test --locked -p ardia-app --lib` (and other crates in `crates/`)
- Boundary and convention checks:
  - `node apps/browser/src/boundaries.test.mjs`
- `engine/` contains C++ patches and ArdiaCore source code (not compiled with a full Chromium tree in this container; audit statically and cross-check against `crates/ardia-engine*`).

## How you rate severity

- **Critical:** Remote code execution from a web page, universal XSS (UXSS), sandbox escape, updater signature bypass leading to arbitrary code execution, or full cross-origin / cookie / password theft by an unprivileged web page.
- **High:** Plugin sandbox escape or capability bypass (e.g. arbitrary file read/write or command execution without permission), local privilege escalation or unauthenticated control-socket takeover from a website or unauthorized process, AEAD/encryption break in sync, private-window data leakage to disk or normal profile, or address-bar / permission-dialog spoofing that tricks a user into granting sensitive access.
- **Medium:** Path traversal limited to non-critical files, partial origin/profile confusion, authenticated logic bugs in backend services, or local DoS triggered by untrusted web/sync/import input that persists across restarts.
- **Low:** Non-persistent crash/panic from malformed input with no memory corruption or data leak, minor information disclosure, or defense-in-depth hardening gaps without a concrete exploit path.

## Anything to leave alone

- Bugs that require an attacker who already has arbitrary code execution or full control of the user's unlocked local OS account.
- Pure volume/resource denial of service without persistence or privilege impact.
- Upstream-only Chromium or Helium vulnerabilities not caused by Ardia's code or patches.
- Social engineering or phishing without a browser UI/spoofing defect.
- Missing hardening or theoretical issues with no realistic attack path.
