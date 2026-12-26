# Hiddify app threat model

## What this project does

Hiddify is a multi-platform proxy and VPN client (Android, iOS, Windows, macOS, Linux) used mostly by
people in censored networks (Iran, Russia, China). The Flutter app (`lib/`) is the UI. The
`hiddify-core` submodule (Go) does the real work: it parses profiles, builds a sing-box config, and
runs the tunnel. It contains the `hiddify-sing-box` fork of sing-box and `ray2sing`, which converts
share links into sing-box outbounds. Read `docs/` and `hiddify-core/docs/` for the code map; the
paths below are starting points.

A compromise can expose the user's real IP address, their traffic, or the servers and credentials
of their profiles, to the network censor or to a hostile server operator. On desktop a part of the
core runs elevated (root or SYSTEM), so a compromise there can also give root on the user's computer.

## Where untrusted input enters

- **Subscriptions and profiles**: a URL the user adds. The server that answers controls the body
  (base64 lists of share links, Clash YAML, sing-box JSON, Xray JSON, WireGuard confs) and the
  headers (`profile-title`, `subscription-userinfo`, `profile-update-interval`,
  `content-disposition`, ...). Profiles also come from the clipboard, QR codes, files, and deep
  links (`hiddify://`, `clash://`, `sing-box://`, `lib/core/router/deep_linking/`). Treat all of
  this as hostile. Parsing is in `hiddify-core/v2/profile`, `hiddify-core/v2/config`,
  `hiddify-core/ray2sing` and `lib/features/profile`.
- **Encrypted configs** (`hiddify-core/v2/confenc`) and remote config options.
- **The network**: proxy servers, DNS answers, and on-path attackers (the censor) for every
  protocol the core speaks, including TLS/uTLS/Reality handshakes and the DNS-over-* clients.
- **Local interfaces**: the core's gRPC on loopback and the Clash API; the elevated desktop
  service (`admin_bgservice`, `HiddifyAdminBG`) reached with a secret (`control.secret`); the
  local SOCKS/HTTP proxy ports, which LAN sharing can open to the local network; `HiddifyCli app
  <command>`. Another unprivileged local user or app, or a device on the LAN, is an attacker.
- **App updates**: the appcast (`appcast.xml`) and the downloads it points to.

## Components that matter most / least

- Most: profile and subscription parsing, ray2sing, config building, the elevated desktop service
  and how it authenticates its callers, routing and DNS leaks (traffic or DNS that bypasses the
  tunnel while it reports "connected"), the kill switch, the local proxy ports and their password,
  LAN sharing and its guard.
- In scope, lower: the Flutter UI and its local database (`drift`), diagnostics and log export
  (they must not leak server addresses or credentials unless the user asks for it).
- Out of scope: third-party code vendored under `hiddify-core/hiddify-sing-box/replace/*` when the
  bug is the same upstream (report it, but say it is upstream), `third_party/`, build and release
  scripts, CI workflows, and store/packaging metadata.

## How to exercise it

- The core builds to `hiddify-core/bin/HiddifyCli`. `HiddifyCli parse <file>` turns a profile into a
  sing-box config, `HiddifyCli build` builds the full config, `HiddifyCli run` runs the core with its
  gRPC control (see `--help` and `hiddify-core/cmd/`). `parse` is the easiest way to feed in a
  hostile subscription.
- Go tests: `cd hiddify-core && go test -tags "$(make -s NAIVE=0 print-CLI_TAGS)" ./v2/... ./cmd/...`.
  ray2sing is its own module: `cd hiddify-core/ray2sing && go test ./...`.
- Flutter tests: `flutter test` at the repository root (`test/`).
- The audit has no network, so no real server is reachable; use loopback servers in tests.

## How we rate severity

- Critical: remote code execution, or local privilege escalation to root/SYSTEM through the
  elevated desktop service, from input an attacker can send (a subscription, a share link, a
  network peer, a local unprivileged process).
- High: a hostile subscription or server that can read or write files outside the app's data, or
  make the app connect to a server the user did not choose; the user's real IP address or DNS
  queries leaking outside the tunnel in a default configuration; authentication bypass on the
  elevated service, the gRPC control, or a password-protected local proxy port; memory corruption
  in the Go core's cgo or unsafe code.
- Medium: a leak that needs a non-default setting; a crash or hang of the core from a hostile
  subscription, share link, or network peer (the user loses the connection in a censored network,
  so a remote DoS is at least medium); disclosure of server credentials in logs or diagnostics.
- Low: a crash from a malformed local file the user chose; UI-only issues.
- Fingerprinting of a protocol by a censor is a real concern but usually a design issue: report it
  as low unless the core deviates from the protocol's own reference behaviour.

## Anything to leave alone

- The app is used in censored networks on purpose: options to skip certificate verification,
  insecure ciphers, TLS fragmentation, and DNS tricks exist because users ask for them. Report them
  only when they are on without the user choosing them.
- Secrets in the build (`HIDDIFY_PRIVATE_KEY`, `PSIPHON_CONFIG`) are not in the repository; a build
  without them is expected.
