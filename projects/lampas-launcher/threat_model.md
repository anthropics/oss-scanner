# Lampas Launcher threat model

## Project and scope

Lampas Launcher (`justbecauseph/lampas-launcher`, Apache-2.0) is a cross-platform Rust + GPUI (`0.3.0`) desktop Minecraft launcher for the Lampas SMP server. It targets Windows (x64: portable `.exe`, NSIS installer, and Microsoft Store MSIX) and Linux (x64: AppImage and `.tar.gz`).

Workspace crates in scope on `main`:

- `crates/lampas-launcher-core` (highest priority): security policy enforcement (`policy_config/`), OAuth/PKCE sign-in and credential storage (`auth_services/`), crash-safe sync/repair/move filesystem engine (`sync_storage/`), 6-format config patcher (`config_patch/`), Minecraft/Fabric/Java runtime bootstrap and process lifecycle (`mc_runtime/`), diagnostic scrubber/bundler (`diagnostics/`), Windows MSIX/DPAPI helpers (`platform_win/`), and optional Discord Rich Presence IPC (`auth_services/discord_presence.rs`).
- `crates/lampas-launcher-gpui`: native GPUI desktop UI, `backend_bridge.rs`, single-instance lock and wakeup (`single_instance.rs`), Win32 system tray (`tray.rs`), IME/text input (`widgets/text_input.rs`), window metrics/GDI capture (`win_metrics.rs`), and icon/asset loading (`assets.rs`).
- `crates/lampas-launcher-cli`: CLI runner for benchmarks, config-patch parity checks, and Windows platform checks.
- Packaging and release scripts where they affect install, update, or integrity security: `packaging/nsis/installer.nsi`, `packaging/msix/AppxManifest.prod.xml`, `scripts/package-win.ps1`, `scripts/package-msix.ps1`, `scripts/package-linux.sh`, and `scripts/security-artifacts.py`.

Out of scope: third-party dependencies (`gpui`, `reqwest`, `tokio`, etc. - attribute upstream bugs to the owning crate), Minecraft itself, arbitrary player-installed mods/resource packs/shaders, or an attacker who already has code execution as the OS user.

## Trust boundaries and untrusted inputs

- **Remote HTTP traffic and downloads:** responses, headers, redirects, JSON payloads, and downloaded artifacts from Lampas Portal, pack CDNs (`storage.railway.app`, `t3.storageapi.dev`, Modrinth, ForgeCDN), Mojang/Fabric metadata and Maven endpoints, GitHub Releases / Microsoft Store Display Catalog, and cosmetic image hosts.
- **Loopback OAuth callback:** `127.0.0.1:0` `GET /callback` listener during browser OAuth + PKCE sign-in (reachable by other local processes or crafted browser redirects).
- **Local IPC:** single-instance wakeup channel (`single_instance.rs`) and optional Discord Rich Presence named pipe / Unix socket (`discord_presence.rs`).
- **Files on disk:** user-imported `.jar`/`.zip` mods, shaders, and resource packs; existing config files (`json`, `toml`, `yaml`, `ini`, `properties`, `text`, `options.txt`); symlinks, junctions, and reparse points inside or adjacent to the game directory; interrupted move journals (`directory-move.json`); and Minecraft stdout/stderr log streams.
- **User configuration and platform paths:** user-edited `config.json` (custom Portal URLs, custom Java paths, custom JVM flags) and Windows MSIX `LocalCache` redirected paths.

## Security goals and priority areas

- **Auth and credential confidentiality:** send credentials and bearer tokens only to approved Portal origins (`portal_policy.rs`, `transport_policy.rs`), never leaking them across redirects or to artifact/cosmetic CDNs. Store saved sign-ins only in OS-protected storage (`credential_store.rs`: Windows DPAPI v10 AES-256-GCM + `Local State`, Linux Secret Service keyring, or memory-only fallback - never plaintext on disk). Enforce OAuth state, PKCE, host header, and single-use callback rules (`auth.rs`). Redact tokens and PII from `launcher.log` (`privacy.rs`, `logger.rs`) and diagnostic `.zip` bundles (`diagnostics/scrubber.rs`).
- **Filesystem containment and integrity:** canonicalize relative paths strictly (`path_policy.rs`: traversal, drive/UNC prefixes, ADS `:`, DOS device names, trailing dots/spaces, and symlink/junction/reparse ancestry checks). Protect `PROTECTED_PLAYER_DATA` (`saves/`, `screenshots/`, `logs/`, `crash-reports/`, `options.txt`, `servers.dat`, etc.) and reserved `.lampas/` paths. Verify downloads via streaming SHA-256 / SHA-1 digests with atomic placement (`file_transfer.rs`, `sync_engine.rs`, `minecraft_bootstrap.rs`, `fabric_meta.rs`). Maintain integrity holds (`sync_safety.rs`), crash-safe 6-phase cross-drive directory moves (`game_directory.rs`), and safe removal (`game_files_removal.rs`).
- **Command and JVM execution safety:** enforce `java_args_policy.rs` classification blocking launch-target overrides (`@argfile`, `-jar`, `-m`, positional targets, and launch-authority `-D` properties) and flagging privileged JVM options (`-javaagent`, `-agentlib`, `-XX:OnError=`, etc.). Spawn, adopt (via `-Dlampas.launcher.session=...`), and terminate game processes safely (`game_runner.rs`, `game_session.rs`).
- **Memory safety and parser robustness:** audit all `unsafe` blocks (primarily Win32 FFI in `credential_store.rs`, `discord_presence.rs`, `game_session.rs`, `platform_win/mod.rs`, `tray.rs`, `single_instance.rs`, `win_metrics.rs`, and `assets.rs`, plus Unix `setsid`/`kill` and UTF-8 framing in `game_log_stream.rs`). Enforce response, log, and archive size bounds and safe parsing across the 6-format config patcher (`config_patch/`).
- **Packaging and installer safety:** prevent NSIS DLL hijacking or unsafe path handling (`packaging/nsis/installer.nsi`), keep MSIX capabilities minimal (`packaging/msix/AppxManifest.prod.xml`), and ensure release checksum/SBOM scripts stay accurate and safe.

## How to exercise it

- Run `cargo test --workspace --locked` from `/src` (covers `policy_config_tests`, `auth_services_tests`, `sync_storage_tests`, `config_patch_parity`, `mc_runtime_tests`, `diagnostics_tests`, and unit tests). All dependencies are pre-fetched and `CARGO_NET_OFFLINE=true` is set.
- `target/debug/lampas-launcher-cli` exposes config-patch parity and benchmark commands.
- `target/debug/lampas-launcher-gpui` supports `--version` and `--mock`, but the headless Linux scan container has no X11, Wayland, or Vulkan GPU. Focus dynamic reproduction on `lampas-launcher-core` tests, `lampas-launcher-cli`, and unit tests; inspect Windows-only `#[cfg(windows)]` code statically.

## How you rate severity

- **Critical:** arbitrary code execution or command injection from remote metadata, CDN responses, config patches, or unprivileged local OAuth/IPC input (for example, bypassing `java_args_policy.rs`, writing/overwriting executables or JARs outside containment, or installer privilege escalation); remote or cross-origin theft of Portal session tokens, refresh tokens, or Minecraft access tokens.
- **High:** path traversal or symlink/junction escape reading, writing, or deleting outside the game directory or overwriting `PROTECTED_PLAYER_DATA`; digest verification or integrity-hold bypass accepting tampered managed files or runtime artifacts; credential storage fallback writing plaintext secrets to disk or exposing DPAPI/keyring secrets; memory corruption or UB in `unsafe` code reachable via realistic input; SSRF or redirect bypass reaching arbitrary internal/private hosts or leaking auth headers.
- **Medium:** sensitive token or PII leakage into `launcher.log` or diagnostic bundles (`scrubber.rs`, `privacy.rs`); crash-recovery journal corruption causing data loss in user game folders; bounded-limit bypass causing OOM or disk exhaustion from malformed remote metadata or game logs; UI/state panics triggered by crafted server status, manifest, or log output.
- **Low:** hardening gaps requiring local same-user write access to `config.json` or non-default development flags (`LAMPAS_ALLOWED_PORTAL_HOSTS`, `DevelopmentPortalPolicy`), or defense-in-depth improvements without a direct security boundary breach.

## Anything to leave alone

- Malware or attackers already running with full OS user privileges reading a live Minecraft access token from the running Java process (`SECURITY.md` documents this boundary explicitly).
- Malicious code inside player-installed mods, shaders, resource packs, or a user-chosen custom Java runtime.
- `DevelopmentPortalPolicy` or `LAMPAS_ALLOWED_PORTAL_HOSTS` behavior in non-production dev mode unless it can be enabled in packaged production builds (`PortalPolicy::is_packaged_production()`).
- Missing GUI rendering in headless Linux containers without Wayland/X11/Vulkan.
- Cosmetic UI bugs or layout glitches with no security impact.
