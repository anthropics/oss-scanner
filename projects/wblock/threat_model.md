# Threat model

## What this project does and where untrusted input enters

wBlock is a free, open-source (GPL-3.0) Safari content blocker and browser security layer for macOS, iOS, iPadOS, and visionOS (over 3 million App Store downloads and 4.9 stars across Apple platforms). It compiles uBlock Origin, AdGuard, and ABP filter lists into native WebKit Content Blocker bytecode across five isolated Safari content blockers (up to 750,000 rules), layers up to 30,000 Safari Declarative Net Request (DNR) rules inside `wBlock Scripts`, and runs scriptlets, procedural cosmetics, UserCSS, and a Greasemonkey-compatible userscript engine (`GM_*` / `GM.*`).

Untrusted input enters at four main boundaries:
1. **Untrusted web pages** interacting with `wBlock Scripts` (`extension-src/content.js`, `background.js`, `userscript-injector.js`, `zapper-content.js`, `no-autoplay-gate.js`) and injected scriptlets/procedural cosmetics (`Packages/wblock-engine/js/`).
2. **Remote and custom filter lists, diff patches, and user rules** downloaded over HTTP/HTTPS and parsed/compiled by the custom Rust engine (`Packages/wblock-engine/crates/wbe`) and the Swift download/diff/storage services (`wBlockCoreService/`).
3. **Third-party userscripts and UserCSS themes** running inside the userscript engine, especially outbound `GM_xmlhttpRequest` calls constrained by `@connect` host allowlists, redirect-destination checks, and cookie/credential stripping.
4. **Cross-process and synced state**: WebExtension-to-native host messaging, App Group shared files coordinated by `FileLock`, LZ4-compressed Protocol Buffer artifacts, local backup imports, and iCloud sync records.

## Components that matter most / least

**Highest priority (in scope):**
- `Packages/wblock-engine/crates/wbe/`: Rust parser, compiler, WebKit Content Blocker and Safari DNR lowering, C FFI boundary (`ffi.rs`), and memory-mapped runtime binary reader (`memmap2`).
- `extension-src/`: Safari Web Extension background worker, content scripts, userscript injector, `GM_xmlhttpRequest` `@connect` allowlist and fail-closed redirect verification, ambient cookie/credential isolation, scriptlet injection, and page-to-extension messaging.
- `Packages/wblock-engine/js/`: Procedural cosmetic filtering and scriptlet implementations executing inside untrusted page origins.
- `wBlockCoreService/`: Filter list fetching and diff patching, URL/domain normalization, Protobuf/LZ4 artifact storage, backup/restore, iCloud sync reconciliation, `FileLock`, and native messaging.
- `FilterUpdateAgent/`, `FilterUpdateService/`, `FilterUpdateLoginItem/`: Background macOS filter update daemon and process boundaries.

**Lower priority / platform notes:**
- Pure SwiftUI/AppKit presentation views (`wBlock/` UI layout), localizations (`*.lproj`), `docs/`, and `AppStoreScreenshots/` are lower priority unless they cross a trust boundary.
- Apple-platform Swift targets require macOS/Xcode to compile; the Linux scanner container builds and executes the Rust engine (`Packages/wblock-engine`) and the JavaScript/WebExtension test suites (`Packages/wblock-engine/js` and `scripts/test_*.mjs`), while the complete Swift codebase is available at `/src` for static analysis.

## How to exercise it

All Linux-compatible test suites run offline inside `/src`:
- Rust compiler, sharding, and FFI unit tests: `cd /src/Packages/wblock-engine && cargo test --offline --workspace` (skip `affinity_plans_match_the_one_blocker_oracle` for a fast ~3s run, or include it for the full oracle sweep).
- Procedural cosmetics and scriptlets (177 Node tests): `cd /src/Packages/wblock-engine/js && npm test`
- Safari Web Extension background/content/userscript-auth/DNR suites (19 Node test scripts): `cd /src && for t in scripts/test_*.mjs; do node "$t"; done`

## How we rate severity

- **Critical:** Remote code execution; arbitrary cross-origin data exfiltration or UXSS from an untrusted webpage via `wBlock Scripts` or the userscript bridge; bypass of `GM_xmlhttpRequest` `@connect` host allowlists or cookie/credential isolation allowing an untrusted page or restricted script to read authenticated cross-origin responses; exploitable memory corruption (use-after-free, out-of-bounds write, FFI UB) in `wblock-engine` triggered by a remote filter list or web input; privilege escalation across macOS LaunchAgent/service boundaries.
- **High:** Memory safety bugs or FFI UB/panics in `wblock-engine` without a full exploit; bypass of userscript frame authorization or fail-closed redirect verification; path traversal or arbitrary file overwrite via filter updates, backup import, or iCloud sync payloads; cross-origin policy bypass allowing a malicious site to disable filtering or inject scripts into another origin.
- **Medium:** Non-trivial denial of service (catastrophic regex backtracking, unbounded memory growth, or persistent crash loop from a crafted filter list or webpage); same-origin CSS/selector injection; cross-origin metadata leaks without credentials.
- **Low:** Defense-in-depth hardening, minor spec deviations without security impact, or local issues requiring prior write access inside the App Group container.

## Anything to leave alone

- Missed ads, broken website layouts, or anti-adblock regressions caused by upstream third-party filter lists (tracked as regular issues rather than security vulnerabilities).
- Bugs solely inside third-party upstream userscripts unless wBlock's sandbox, `@connect` enforcement, or bridge messaging makes them exploitable beyond the script's declared permissions.
- Expected inability to invoke `xcodebuild` or Apple SDK frameworks inside the Linux container.
