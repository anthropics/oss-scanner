# Threat model

## What this project does and where untrusted input enters

Velocity is a Minecraft server proxy. Players connect to it, it authenticates them with Mojang, and
it relays their connection to one of several backend servers, telling the backend who the player is
(player info forwarding). It is usually the only part of a network that is open to the internet.

**In scope: everything a client sends (serverbound).** Anyone who can open a TCP connection controls
every byte, starting with the handshake that picks the protocol version and the host name. Legacy
ping, status and login are handled before authentication. After login, a player also controls plugin
messages, chat, commands, tab completion, client settings, cookies and resource pack responses, and
raw packets that Velocity forwards without decoding.

Also in scope, but off by default: the GameSpy 4 query listener (UDP, `GameSpyQueryHandler`), and
HAProxy's PROXY protocol, where the operator has to restrict who can connect.

**Trusted:** the backend servers, installed plugins, `velocity.toml`, the forwarding secret, the
console and Mojang's session server. A backend may move, message or kick any player through the
BungeeCord plugin channel. A *client* must never be able to do this.

## Components that matter most / least

Paths are under `proxy/src/main/java/com/velocitypowered/proxy/`. The issues that matter most:

- **Identity:** joining as another player, skipping authentication or encryption in online mode, or
  getting a forged name, UUID, IP address or profile property to a backend. See
  `connection/client/InitialLoginSessionHandler`, `AuthSessionHandler`, `crypto/`,
  `connection/PlayerDataForwarding` and the client's host name in legacy and BungeeGuard forwarding
  (`HandshakeSessionHandler.cleanVhost`, `VelocityServerConnection`).
- **Leaking the forwarding secret**, or a way to have attacker-chosen data signed with it.
- **Taking the proxy down:** a few packets or connections that exhaust heap or direct memory, stall
  an event loop that other players share, leak buffers, or crash the process. See
  `protocol/netty/` (framing, decompression, the play packet queues), `protocol/ProtocolUtils` and
  the `decode` methods in `protocol/packet/`.
- **Getting past a limit:** the packet limiter (`network/limiter/`), the login rate limit, the
  command and tab completion limits, or the pre-login size checks in `MinecraftVarintFrameDecoder`.
- **State confusion:** packets in an unexpected order or state (login, configuration, play, server
  switches) that reach a handler which assumes otherwise, or that desynchronize the connection to
  a backend so that data is read as a different packet or belongs to another player.
- **Running proxy commands without the permission** they require.

Native compression and encryption come from `io.papermc.crumple:crumple` (PaperMC/crumple).
Memory-safety bugs in it that client data reaches through Velocity are in
scope; report them here and name the library.

Out of scope: test code, `build-logic/`, `proxy/deprecated/` and metrics.

## How to exercise it

Run one test with `./gradlew :velocity-proxy:test --tests '<class>'`. The image is offline, so leave
Javadoc out of a full build (`build -x javadoc`).

- Decoder level: put the handler in a Netty `EmbeddedChannel` and write the crafted bytes to it, as in
  `proxy/src/test/java/com/velocitypowered/proxy/protocol/netty/MinecraftVarintFrameDecoderTest.java`.
  Tests that reach compression or encryption must first call `CrumpleTestSupport.load()`.
- Handler level: see `HandshakeSessionHandlerTest` and `ClientConfigSessionHandlerTest`.
- The whole proxy: run the `-all` jar from `proxy/build/libs/` in an empty directory. It writes a
  default `velocity.toml` and listens on port 25565. There is no Mojang to authenticate against
  offline: set `online-mode = false`, or point `-Dmojang.sessionserver=<url>` at a local stub.
  `-Dvelocity.packet-decode-logging=true` shows why a packet was rejected.

## How you rate severity

Rate what a client can do to a proxy with the default configuration, apart from player info
forwarding, which has to be turned on: assume `modern`.

- Critical: code execution; joining as another player on an online-mode proxy; leaking the forwarding
  secret; making the whole proxy unavailable with a few packets or connections before login, where
  no account is needed.
- High: the same proxy-wide outage from a logged-in player; reading or acting on another player's
  connection; forged forwarding data in `legacy` or `bungeeguard` mode through Velocity itself.
- Medium: bounded amplification that matters only with many connections; kicking other players;
  bypassing a rate limit or a command permission with limited impact.
- Low: hardening without a demonstrated impact.

## Anything to leave alone

- A malformed packet that throws and disconnects only its sender. That is the intended error handling.
- Volumetric denial of service, and floods of ordinary connections.
- Backends that can be reached without going through the proxy, or that do not check the forwarding
  data. `legacy` forwarding has no authentication by design.
- Offline mode letting anyone use any name.
- Configuration and system properties that turn protections off or raise limits, such as
  `velocity.increased-compression-cap` or `login-ratelimit = 0`.
- What the backend server does with a packet that Velocity only forwards.
