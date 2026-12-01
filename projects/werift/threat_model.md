# werift security threat model

werift is a TypeScript implementation of WebRTC for Node.js, including DTLS, ICE/STUN/TURN, SRTP/SRTCP, RTP/RTCP, SCTP and the peer connection stack. It is used as a library by server-side real-time communication applications. Audit first-party code in packages/, including the ICE server implementation, rather than merely reporting dependency CVEs.

## Trust boundaries

- Remote peers and unauthenticated network packets are untrusted, including malformed, truncated, oversized, reordered, duplicated and fragmented messages.
- SDP and ICE candidates supplied by an application on behalf of a remote peer are untrusted. Assume signaling integrity only when evaluating the guarantees that WebRTC explicitly delegates to signaling; distinguish an authenticated fingerprint from proof of possession of the peer's key.
- An on-path network adversary or relay may observe, drop, replay, reorder and modify traffic. It must not be able to impersonate a peer with an authenticated certificate fingerprint, bypass integrity protection, or decrypt protected media without the relevant keys.
- A malicious authenticated peer can send arbitrary protocol input. Its authentication does not imply that its input is safe, or that it should affect other sessions or tenants.
- Local configuration, application code and intentionally exposed administrative interfaces are trusted unless the library promises otherwise. Do not assume that an application exposes its signaling or administrative APIs to arbitrary users.

## Priority areas

Review DTLS 1.2 and 1.3 authentication, transcript and key handling, record parsing, replay protection, downgrade and state transitions; ICE/STUN/TURN message validation, authentication, allocation and permission boundaries; SRTP/SRTCP integrity, key derivation and replay handling; RTP/RTCP parsing and packetization; SCTP reassembly, stream state, retransmission and resource limits; and PeerConnection lifecycle and cross-session isolation. Include reachable memory/CPU/resource exhaustion, uncaught exceptions and event-loop stalls from adversarial input. Check protocol parsing boundaries and cryptographic verification against applicable standards and actual callers.

## Severity

- Critical: remotely reachable compromise with exceptional impact, e.g. code execution or broad compromise of independent sessions.
- High: demonstrated peer impersonation, authentication/integrity bypass, disclosure of protected communications or keys, or reliable major service-wide denial of service.
- Medium: materially exploitable limited denial of service, bounded disclosure or integrity impact, or security issues requiring substantial additional preconditions.
- Low: narrowly scoped but real security impact. Do not report speculative hardening, expected protocol behavior, or ordinary bugs without a credible security impact.

Adjust severity to concrete prerequisites, attacker capabilities, deployment assumptions and blast radius. Explain whether impact is confined to the attacker's own connection.

## Audit environment

The checkout is at /src. Node.js 24, npm workspace dependencies, compiled first-party packages, browser E2E dependencies and Chromium/Firefox are prepared during the Docker build. WPT and mediasoup fixtures are initialized at their recorded submodule revisions. The pinned BoringSSL DTLS peer, Pion Go peers and a legacy werift release are prepared locally. The Dockerfile does not execute a particular test suite; choose tests according to the finding.

Examples of test commands from /src (use narrower Vitest filters where useful):

```sh
# All workspace test scripts; some suites need local browser or socket fixtures.
npm run test:small
npm run test:node-ts
npm run test --workspace packages/dtls
npm run test --workspace packages/ice
npm run test --workspace packages/ice-server
npm run test --workspace packages/rtp
npm run test --workspace packages/sctp
npm run test --workspace packages/webrtc

# Browser interoperability: dependencies and browser binaries are already present.
npm run ci:silent --prefix e2e
npm run firefox:ci --prefix e2e
npm run ci:silent --prefix packages/rtp/browser-e2e
npm run ci:silent --prefix examples/e2e
npm run ci:silent --prefix examples/turn-loopback/chrome-e2e

# Native/pinned interoperability (explicit opt-in).
WERIFT_REQUIRE_BORINGSSL=1 WERIFT_BORINGSSL_ENFORCE_PIN=1 npm run test:boringssl --workspace packages/dtls
WERIFT_PION_ICE_AGENT=/src/packages/ice/tools/pion-ice-agent/pion-ice-agent npm run test:pion-ice-agent --workspace packages/webrtc
WERIFT_PION_SPED=/src/packages/ice/tools/pion-sped/pion-sped npm run test:pion-sped --workspace packages/ice
WERIFT_PION_WEBRTC_SPED=/src/packages/webrtc/tools/pion-webrtc-sped/pion-webrtc-sped npm run test:pion-webrtc-sped --workspace packages/webrtc
WERIFT_LEGACY_RELEASE=/opt/werift-legacy/node_modules/werift npm run test:legacy-werift --workspace packages/webrtc
npm run test:interop --prefix integration/werift-mediasoup-interop
npm run test:browser --prefix integration/werift-mediasoup-interop
npm run wpt
```

The scanner has no external network access after setup. Use loopback sockets, in-process peers and local media fixtures. Avoid commands that require external signaling, public STUN/TURN servers, a Docker daemon (including the Pion TURN Docker Compose helper), or privileged network namespaces. For scripts that try to reinstall npm dependencies, prefer their underlying local test entry points, or use npm's offline mode. Prebuilt fixtures are interoperability references, not audit targets. The listed commands are entry points, not a claim that every suite has passed offline.

Out of scope: theoretical dependency-only findings without demonstrated first-party impact, production third-party targets, application-specific authorization outside the library contract, and test/example-only behavior unless it affects real library consumers.
