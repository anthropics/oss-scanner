# wgmesh threat model

wgmesh builds WireGuard mesh networks. It runs as root on every node, because it creates
WireGuard interfaces and edits routes and firewall rules.

## Where untrusted input enters

- Peer discovery and exchange (decentralized mode, `pkg/discovery`, `pkg/daemon`, `pkg/rpc`): DHT
  results and UDP exchange messages from any host on the internet. Only holders of the shared mesh
  secret are meant to be able to join; anyone else can still send packets.
- The mesh secret (`wgmesh://v1/...`, `pkg/crypto`): key derivation and message authentication rest
  on it. Anything that leaks it, lets it be guessed, or lets a non-holder forge or replay an exchange
  message matters.
- Centralized mode state (`pkg/mesh`, `pkg/ssh`): the state file holds every node's keys, and values
  from it end up in remote shell commands over SSH.
- The metrics endpoint (`:9090/metrics`) and any local RPC socket.

## Severity

- Critical: a party without the mesh secret joins the mesh, reads or injects mesh traffic, or runs
  code on a node; command injection into the SSH rollout; leaking private keys or the secret.
- High: a remote, unauthenticated crash or resource exhaustion of the daemon; a mesh member
  escalating to code execution on another node; route or AllowedIPs changes that bypass the
  configured access-control groups.
- Medium: information disclosure that does not include keys or the secret (peer lists, endpoints,
  metrics); denial of service that needs mesh membership.
- Low: hardening gaps without a demonstrated exploit.

## Out of scope

`analytics-dashboard`, `cmd/analytics-dashboard`, `pkg/analytics`, `pkg/promo`, `pkg/referral`,
`public/`, `wgmesh.dev/` and the marketing pages: website and growth tooling, not the mesh daemon.
Bugs in WireGuard itself or the Linux kernel.
