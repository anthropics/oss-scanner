# Threat model

Tailscale (this repository) is the client side of a mesh VPN built on WireGuard. It contains
the `tailscaled` daemon, the `tailscale` CLI and web UI, the userspace library stack
(`tsnet/`), public relay infrastructure (`cmd/derper`), and the Kubernetes operator
(`k8s-operator/`, including `cmd/containerboot`). The control plane that nodes talk to is
separate infrastructure. This document covers only the client repository.

## What this project does and where untrusted input enters

`tailscaled` runs as root or an equivalent privileged account so it can manage TUN
interfaces, routing and firewall rules. That makes the daemon itself the primary local
attack surface. Code execution inside `tailscaled` is effectively host compromise.

Untrusted input arrives at these boundaries. Each must hold even when the attacker on the
lower-trust side is fully in control:

- **The internet.** Unauthenticated callers reach DERP relays (frame protocol, STUN,
  bootstrap DNS) and Funnel-published HTTPS endpoints. Anyone may connect and send garbage.
- **Authenticated tailnet peers.** WireGuard keys issued by the control plane grant access
  to PeerAPI, Taildrive file servers, integrated SSH, c2n commands and direct connections.
  Identity alone grants nothing. Every ACL and capability check is a security boundary.
- **Local users.** Any local OS user can reach parts of the daemon's LocalAPI over a Unix
  socket or named pipe (`ipn/ipnserver/`, `safesocket/`). Caller identity comes only from
  kernel-provided credentials. A non-owner must not gain root, another user's authority, or
  control of the host through the daemon.
- **The control plane.** Trusted overall, but its messages are parsed by the daemon and must
  be handled defensively: netmap updates (`tailcfg/`), Noise transport frames
  (`control/controlbase`), TKA network-lock statements (`tka/`). A parsing failure here is a
  client bug even though the sender is trusted.
- **Kubernetes API objects.** Operator inputs are scoped by RBAC. Cluster compromise itself
  is out of scope, but escaping from cluster resources into the tailnet is not.

## Components that matter most

Ordered by damage if wrong:

1. **The privileged daemon boundary.** Anything a local unprivileged user can make root run,
   read or write via `tailscaled`: LocalAPI handlers, c2n commands, self-update, DNS and
   router configuration.
2. **Key and secret handling.** WireGuard node keys, auth/OAuth tokens and TKA signing keys
   held in daemon state. Exposure or cross-node leakage defeats all tunnel security at once.
3. **ACL and capability enforcement** (`ipn/`, `wgengine/filter`). A peer exceeding its
   grants contradicts what the ACL policy promises.
4. **Unauthenticated protocol parsing.** DERP frames, STUN, disco, bootstrap DNS and Funnel
   request handling are reachable by everyone on the internet.
5. **Authenticated service boundaries.** PeerAPI (debug endpoints such as `/v0/env` must
   stay gated to debug-capable peers), Taildrive path handling, SSH authentication,
   Serve/Funnel TLS and hostname validation, `safeweb/`.
6. **Control-plane message parsing and the Kubernetes operator**, including secret and Pod
   management.

Less important but in scope where they touch untrusted input: `tempfork/` third-party code,
miscellaneous `cmd/` tools, `prober/`, web client assets.

## How to exercise it

- Build with the repo's toolchain wrapper, not system Go. `./tool/go` fetches the pinned
  Tailscale Go fork on first use, so do this during image setup while online.
- Tests: `./tool/go test ./...`. Some packages need root or kernel features such as
  `/dev/net/tun`. CI runs those under sudo. In a container they may fail or skip. Fuzz seed
  corpora run as part of normal tests.
- Fuzz targets live next to the parsers they exercise: DERP frames, disco, `net/packet`,
  STUN, NAT-PMP/PCP, `control/controlbase`, TKA AUMs and session-recording SPDY. Run one
  directly with `./tool/go test -fuzz=FuzzReadFrame -fuzztime=60s ./derp`.
- Whole-system drivers: `cmd/tailscaled`, the CLI, `cmd/derper` and the integration suite in
  `tstest/integration`.

This document describes goals and priorities. Package names and internal structure change,
so check the scanned revision's source for specifics.

## How you rate severity

Rate by attack vector: how far outside trust an attacker starts and what they gain. The
further out, the more severe the same bug: internet caller first, then ACL-granted peer,
then privileged local actor. Grants define boundaries. A peer or exit node seeing what its
grants already permit is by design. Crossing into what they do not permit is not.

- **Critical**: unauthenticated RCE through any internet-reachable surface or via
  control-plane message parsing. Disclosure of crown-jewel secrets (WireGuard node keys,
  auth/OAuth tokens, TKA signing keys) to anyone not already entitled to them, whatever the
  vector: an endpoint, a peer lacking the grant, a written file. Arbitrary code execution
  as root by a local unprivileged user through the daemon.
- **High**: an authenticated peer exceeding its ACL/capability grants. Unauthorized read or
  write of Taildrive files. SSH authentication bypass. A non-owner local user gaining
  owner-level authority over the daemon. TLS, hostname validation or publication-state
  failures in Serve/Funnel (reaching unpublished endpoints). Memory corruption in native
  code (`tempfork/`) is at least high, more if exploitation is controllable.
- **Medium**: crashes or unbounded resource growth triggered cheaply by one peer. Leaks of
  netmap topology or debug data to peers lacking the relevant capability. Disclosure whose
  content is sensitive only in context (e.g. process environment without credential
  values). Cross-tenant issues in the Kubernetes operator.
- **Low**: impact requiring an already-root local attacker, or exposure between parties who
  are already trusted at that level.

## Anything to leave alone

- Failures of root/kernel-dependent tests inside unprivileged containers. That is the
  environment, not a bug.
- Bandwidth-level denial of service against public DERP relays by unauthenticated clients.
  Operationally expected. Report it only if cheaply triggerable algorithmically or corrupts
  relay state affecting other peers.
- The control plane's own security, hosted infrastructure and the GUI/mobile repositories,
  which live elsewhere. Report those through their own channels.
