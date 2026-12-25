# Threat model

## What this project does and where untrusted input enters
saorsa-webrtc carries voice, video and data calls over ant-quic streams and datagrams. It has a core library, codecs, audio capture, a CLI, a Tauri plugin and a C interface for mobile apps.

Signalling messages, session descriptions, RTP and RTCP packets, encoded media and data channel content from a remote peer are untrusted. The remote peer may be an authenticated caller and still be hostile.

## Components that matter most
- `saorsa-webrtc-core`: signalling, call state, stream framing, the RTP bridge and the jitter buffer
- `saorsa-webrtc-codecs`: decoding of remote media, including calls into native Opus and OpenH264 code
- `saorsa-webrtc-ffi`: `unsafe` pointer handling across the C interface

## How to exercise it
- Run `cargo test --workspace --all-features`. Tests that use a sound device cannot pass in a container.

## How we rate severity
- Critical: remote code execution, private key disclosure, or authentication bypass by a remote peer in a default configuration. Also critical: memory corruption from remote media or signalling.
- High: starting audio or video capture without the local user accepting, joining or redirecting another peer's call, or a remote crash with little traffic.
- Medium: resource exhaustion that needs sustained traffic, or memory errors that need a caller to misuse the C interface in a plausible way.
- Low: hardening.

## Out of scope
- C callers that pass invalid or freed pointers, against the documented contract.
- The `stub-codecs` feature, which is for tests only.
- Bugs that exist only in dependencies, including libopus and OpenH264. Incorrect use of them is in scope.
