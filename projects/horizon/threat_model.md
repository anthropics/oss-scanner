# Threat model: Horizon

## What this project does and where untrusted input enters

Horizon is a native Rust client and server for Minecraft: Java Edition. The same engine runs as the game a player starts, as the integrated server behind a single-player or LAN world, and as a dedicated server. Around it sit a launcher that installs and updates builds, a server manager (`horizon-server`), a mod runtime, and an importer for Java modpacks. The scanned branch is `main`, which every release is built from.

Treat all of the following as attacker-controlled.

**Against a player's computer:**

- Everything a server sends, from the status reply in the server list onwards. Joining a server must not give it more than the vanilla protocol does: no code execution, no file access outside its own pack and cache folders, no memory exhaustion from a small packet.
- Resource packs, including the ones a server pushes: zip structure, entry names and sizes, JSON models and blockstates, textures, fonts, sounds, OptiFine-format files and shader packs (GLSL is translated by our own code).
- Data packs and world folders downloaded from elsewhere: NBT, region files, structures and JSON.
- Modpacks (`.mrpack` and other archives) and the mod jars inside them. They are read, never run, by the importer.
- wasm mods. A wasm mod is untrusted code, limited to the host functions it is linked with and to its group's memory and time limits.
- Invite codes, addresses and the peer's traffic in Play with Friends.
- Replies from the mod registry, Modrinth and the update servers.

**Against a server:**

- Every TCP connection to the game port, before and after login, from anyone. Before login no identity is known. After login a player is authenticated but still hostile.
- What a proxy forwards, when the forwarding secret does not match.
- Connections to RCON, the query port and the management WebSocket when an owner has turned them on.
- HTTP requests to the panel and the API on loopback or a tailnet address, including ones a web page makes the owner's browser send.

**Against a relay (`horizon-relay`):** every connection. A relay is public and shared by strangers. The relay itself is also untrusted by the two ends: it must not be able to read or change the game traffic it carries.

## Components that matter most / least

Most important, in this order:

1. **Packet decoding and the connection state machine**: `crates/horizon-protocol/src/`: `frame.rs` and `frame/` (length, compression), `buf.rs` (the reader and its heap budget, `MAX_PACKET_HEAP`), `packets/`, `chunk.rs`, `item.rs` and `item/`, `login_server.rs`, `login_client.rs`, `secure_chat.rs`, `adapter/` (translation for older protocol versions).
2. **The server's handling of players**: `crates/horizon-client/src/lan/`: `conn.rs` and `conn/`, `handshake_gate.rs`, `flood.rs`, `forwarding.rs` (Velocity's HMAC), `containers.rs`, `menu.rs`, `commands.rs`. The dedicated server runs this same code.
3. **Archive and pack parsing**: `crates/horizon-assets/src/zip.rs` (our own zip reader), `crates/horizon-port-pack/src/zip_intake.rs` and `import.rs`, `crates/horizon-client/src/game/world/server_packs.rs` (server-sent packs), `crates/horizon-pack-formats`, `crates/horizon-optifine`, `crates/horizon-shaders`.
4. **The mod boundary**: `crates/horizon-mod-wasm/src/` (`runtime.rs`, `link.rs`, `calls.rs`, `module_cache.rs`) and `crates/horizon-mod-package/src/` (manifests, dependency and content paths, the locks).
5. **Updates and signatures**: `crates/horizon-release-sign/src/`, and in `launcher/src/`: `installer.rs`, `backend/installation.rs`, `update_handoff.rs`.
6. **Play with Friends**: `crates/horizon-friends/src/` (`crypto.rs`, `wire.rs`, `invite.rs`, `host.rs`, `direct.rs`, `portmap.rs`) and `crates/horizon-relay/src/`.
7. **The server manager**: `crates/horizon-server/src/`: `proxy/`, `rcon.rs`, `query.rs`, `management.rs`, `management_tls.rs`, `api.rs`, `panel.rs`.

Least important: `crates/horizon-bench`, `crates/horizon-perf*`, `crates/horizon-bots`, `tools/`, `tests/`, `docs/`, the code generators (`*-api-gen`), and examples. They are developer tools and don't run on players' or owners' machines with untrusted input.

## What counts as a vulnerability here

- Memory unsafety reachable from any input above. The engine has `unsafe` code in hot paths (chunks, SIMD, rendering, the native mod bridge).
- Code execution, or reading or writing a file outside the intended folder, from a server, pack, world, modpack or wasm mod.
- One connection, or a few, taking down a server or a client: a panic on a server thread, an unbounded allocation, or work far out of proportion to the bytes sent. A panic counts when a remote peer can cause it.
- Joining as someone else in online mode, skipping the whitelist or a ban, running a command without the permission for it, or getting past the forwarding signature.
- Item duplication, or changing another player's inventory or a protected block, by sending packets a vanilla client would not. Medium at most, unless it also crashes the server.
- An update or first install that accepts a file the signed list does not cover, or an older build presented as the newest.
- Reading or forging Play with Friends traffic, or joining without the code.
- Using the panel, the API, RCON or the management socket without the credentials, including from a web page in the owner's browser.
- A wasm mod escaping its sandbox, or getting past its memory or time limits.

Bugs of these kinds have been found and fixed before: collections in packets that allocated far more than the packet's size, a proxy replay buffer without a limit, a favicon decoded before its size was checked, a server address that could run a command on Windows, and a native mod that got past the consent check through a local subcrate. The repository's published advisories describe them. Variants of those are especially welcome.

## What is not a vulnerability here

- **Native mods doing anything the player can do.** They are not sandboxed, and the player is asked before one is allowed. Getting one to load without that consent is a vulnerability.
- Someone who can already write to the game or server folder, or who runs as the same user. The control socket (`horizon-ctl`), `.horizon/api.json` and the server folder are guarded by file permissions, and whoever has them controls the game or the server by design.
- `horizon-server update --archive` and `packaging/server/install.sh --archive`, which install a local file without a signature check and say so.
- `online_mode = false`: anyone can then join under any name, as in vanilla.
- An operator using operator commands, or an owner's own configuration.
- Cheating that a vanilla server would not stop either (movement, reach, ESP). The anti-cheat is best effort.
- Behaviour that matches the vanilla game, unless it leads to one of the outcomes listed above.
- Panics in tests, benchmarks and developer tools, and advisories in dependencies without a path from the inputs above.

## Build, run and test

Everything was built in `/src` with the dev profile, so debug assertions and overflow checks are on.

- Programs are in `target/debug/`: `horizon-server`, `horizon-ctl`, `horizon-prepare`, `horizon-relay` and `horizon-client` (the engine without audio and controllers, as the dedicated server ships it).
- Tests of the crates that read untrusted input: `cargo test --locked $HORIZON_SCAN_CRATES --lib --bins --tests`. For one crate: `cargo test --locked -p horizon-protocol`. The first reuses what is built; a single crate may rebuild a few dependencies, which works offline.
- Robustness tests to start from: `crates/horizon-protocol/tests/packet_robustness.rs`, `crates/horizon-shaders/tests/parser_robustness.rs`, `crates/horizon-client/src/game/network/lan_actions/provenance_fuzz/`.
- `horizon-client` is one very large crate. Its unit tests (`cargo test --locked -p horizon-client --lib`) are not prebuilt and need a long time and a lot of memory to compile, so prefer a small reproduction against the crate that holds the parser.
- `launcher/` is a separate workspace with its own lockfile. Its dependencies are fetched but it is not built.
- **A world can't be started in this image.** Horizon needs data prepared from Mojang's own server jar, which we may not redistribute. Reproduce findings with a unit test, a small Rust program against the crate, or a raw connection to `horizon-relay`, which runs without that data.

## Severity

- **Critical**: code execution on a player's or an owner's computer without a click beyond joining a server or accepting a connection, or an update that installs something unsigned.
- **High**: code execution or a file write outside the intended folder from a pack, world, modpack or wasm mod; joining as someone else in online mode; an unauthenticated connection that takes a server down; reading Play with Friends traffic.
- **Medium**: a logged-in player who can crash a server, a malicious server that can crash a client or exhaust its memory, or a permission check that can be skipped.
- **Low**: small information leaks, and a crash from a file the player has to install by hand.

## Reports

A report needs the input or the steps that reproduce it, the commit, and the file and line. A failing test in the affected crate is the best form. A suggested patch is welcome when it is small and comes with that test. Please report one finding for one root cause, even when several packets or files reach it.
