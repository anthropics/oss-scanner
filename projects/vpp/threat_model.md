# VPP Threat Model

This document describes the security model of FD.io VPP (Vector Packet
Processing) for automated and manual security review. It is consistent with
`SECURITY.md` and `docs/aboutvpp/security/`. Where they disagree, `SECURITY.md`
is authoritative.

## 1. System overview

VPP is a userspace network forwarding engine written in C. It runs as one
long-lived, highly privileged process (usually root, or with `CAP_NET_ADMIN`,
`CAP_SYS_RAWIO` and hugepage/VFIO access). It processes packets in vectors
through a graph of nodes (`src/vlib`, `src/vnet`, `src/plugins/*`). Most
features are loadable plugins that run in the same address space with no
isolation between them.

Major components:

| Component | Location | Role |
|---|---|---|
| Infrastructure library | `src/vppinfra` | Memory allocators, vectors, pools, hashes, formatting, parsing (`unformat`) |
| Graph and scheduler | `src/vlib` | Node graph, buffers, threads, CLI, API server (`src/vlib/api`) |
| Network stack | `src/vnet` | Ethernet, L2, IPv4/IPv6, FIB, MPLS, SRv6, IPsec, TCP/UDP, session layer, TLS, crypto |
| Plugins | `src/plugins` | Device drivers (DPDK, AF_XDP, AF_PACKET, RDMA, memif, vhost-user, tap, …), protocols (NAT, ACL, IKEv2, WireGuard, DHCP, DNS, BFD, VRRP, LISP, GTP-U, VXLAN, GENEVE, QUIC, HTTP, BGP, OSPF, IS-IS, …) |
| Shared memory / IPC | `src/svm` | Shared-memory segments, FIFOs and message queues used by the API and host stack |
| Host stack client library | `src/vcl` | VPP Comms Library and LD_PRELOAD shim (`ldp`) linked into applications |
| API clients and tools | `src/vpp-api`, `src/vat`, `src/vat2`, `src/tools`, `extras/` | Binary API client libraries, test and config tools |
| Tests | `test/` | Python test framework (not shipped) |

## 2. Trust boundaries and attacker model

### 2.1 Untrusted: the network dataplane (primary attack surface)

**Assumption:** An attacker can send arbitrary, malformed, fragmented,
reordered or high-rate packets to any interface that VPP receives on. The
attacker has no credentials and no local access.

This is the main area of concern. **Any memory-safety bug, crash, assert,
infinite loop, or unbounded resource use that crafted packets can trigger is a
security vulnerability.** This applies whatever feature or plugin handles the
packet, provided that feature is enabled in a realistic configuration.

Dataplane input includes:

- **L2/L3/L4 parsing:** Ethernet, VLAN/QinQ, ARP, IPv4/IPv6 (options, extension
  headers, fragments and reassembly), ICMP/ICMPv6 (ND, RA, MLD), IGMP, MPLS,
  SRv6 SRH, UDP, TCP (including options, SACK and state machine).
- **Tunnels and encapsulations:** VXLAN, VXLAN-GPE, GENEVE, GRE, IPIP, GTP-U,
  L2TP, LISP, NSH, PPPoE, MAP-E/T, PVTI, ILA. Inner packets are attacker-controlled
  too.
- **Crypto protocols:** IPsec ESP/AH (decrypt, anti-replay, padding and ICV
  checks), WireGuard handshake and data, IKEv2 (payload parsing before
  authentication), TLS (OpenSSL / mbedTLS / picotls engines), QUIC, SRTP.
- **Control protocols that VPP terminates:** DHCP client/server/proxy, DNS
  resolver/proxy, BFD, VRRP, LACP, LLDP, CDP, IGMP, IPv6 ND/RA, IS-IS, OSPF, BGP,
  ARP/ND neighbor learning.
- **Stateful features:** NAT44/NAT64/det44/CGNAT, ACL (stateful sessions), CNAT,
  load balancer, policer, conntrack-style session tables, SASC, DDoS filter,
  flowprobe/IPFIX, sflow.
- **Host stack servers exposed to the network:** TCP/UDP/TLS/QUIC sessions,
  `http`, `http_static` (static file server, including path handling),
  `prom` (Prometheus exporter), and `ssh` (network CLI, experimental).
- **Packet-trace and formatting paths:** `format_*` functions run on received
  packet contents when tracing or pcap is enabled. These are reachable from the
  dataplane once tracing is on (for example GHSA-rc9p-89wj-mx7h in VRRP).

Attacker goals to consider:

1. **Remote code execution** in the VPP process through out-of-bounds
   read/write, use-after-free, double free, integer overflow/underflow in length
   arithmetic, or type confusion during header parsing. Watch especially
   `vlib_buffer_t` `current_data`/`current_length` handling, chained buffers,
   `vlib_buffer_advance`, and fixed-size stack copies.
2. **Denial of service:** process crashes (`ASSERT` is compiled out in release,
   but `clib_panic`, NULL dereference and abort are not), worker thread stalls,
   infinite loops on malformed TLVs, exhaustion of pools, hash tables, buffers,
   reassembly contexts, NAT sessions, TCP connections or the main heap, and
   algorithmic complexity attacks on hashes and classifiers.
3. **Information disclosure:** leaking uninitialised buffer or heap memory into
   transmitted packets (padding, ICMP errors, echo replies, reassembled
   packets), or timing side channels in crypto comparisons.
4. **Security policy bypass:** evading ACLs, IPsec SPD/SA selection, NAT,
   uRPF, DDoS filter, or classifier rules through fragmentation, overlapping
   fragments, tunnel nesting, header ambiguity, or checksum and offload flag
   confusion.
5. **Crypto weaknesses:** predictable IVs or nonces (see CVE-2022-46397),
   anti-replay window bypass, missing ICV/MAC checks, non-constant-time
   comparisons, accepting unauthenticated IKEv2/WireGuard state changes, and
   key material left in freed memory.
6. **Protocol state attacks:** spoofed control traffic (ARP/ND poisoning, RA
   injection, DHCP spoofing, VRRP/BFD/IS-IS/OSPF/BGP session manipulation)
   beyond what the protocol itself permits when authentication is configured.

### 2.2 Semi-trusted: peers sharing memory or devices with VPP

These peers have no administrative rights over VPP. A compromised peer must not
be able to take over VPP or affect other tenants. Bugs here are in scope.

- **memif peers** (`src/plugins/memif`, `extras/libmemif`): another process or
  container that shares descriptor rings and buffers. Descriptor indices,
  lengths, offsets and region IDs from the peer are untrusted. So are
  connection-handshake messages over the control socket.
- **vhost-user guests** (`src/plugins/vhost-user`): VM guests control virtqueue
  descriptors, available/used rings, indirect descriptors and guest physical
  addresses. Guest-to-host memory escape and DoS are in scope.
- **Host stack applications** using VCL / session layer / shared FIFOs
  (`src/svm`, `src/vnet/session`, `src/vcl`): an application attached through the
  session API controls its own FIFO segments and message queues. It must not be
  able to corrupt VPP memory or other applications' sessions through bad FIFO
  head/tail pointers, sizes, or event-queue contents. (An application that can
  reach the binary API socket itself is trusted. See 2.3.)
- **Hardware / virtual NICs and DMA engines** are trusted for memory safety, but
  packet *content* and descriptor-reported lengths and flags (for example RX
  checksum-offload flags and LRO/GRO segment sizes) should be checked where
  practical.

### 2.3 Trusted: management and control plane (out of scope as a vulnerability)

Per `SECURITY.md`, these interfaces sit inside the operator trust domain. Bugs
reached only through them are **ordinary bugs, not security vulnerabilities**:

- **Binary API** over the UNIX socket (`/run/vpp/api.sock`, `socksvr`) and the
  shared-memory API segment (`api-segment`), including all `*.api` handlers,
  VAT/VAT2, the Python/Go/C API bindings, and `linux-cp`/control-plane agents
  that drive it.
- **CLI** over `/run/vpp/cli.sock` (`vppctl`), telnet `cli-listen` on TCP, and
  `exec` scripts.
- **Startup configuration** (`startup.conf`, command-line arguments, YAML
  config used by some plugins).
- **Stats segment** consumers (read-only shared memory). Readers are trusted
  not to tamper with it.
- **Plugin loading:** any `.so` in the plugin path runs with full privilege.
- **Local filesystem and environment** of the VPP host.

**Exceptions worth flagging:** Default deployment settings that expose a
trusted interface beyond the operator domain are in scope. Examples:
world-writable sockets, a CLI bound to a non-loopback TCP address by default,
the `ssh` plugin's authentication logic, `http_static` serving files outside
its configured root, or `prom` exposing more than intended. Authentication
bypass in any network-reachable management service also counts.

## 3. Assets

- Integrity and availability of forwarding (the router/firewall/VPN function).
- Confidentiality and integrity of traffic protected by IPsec, WireGuard, TLS,
  QUIC and SRTP, and of their keys (SA keys, IKEv2/WireGuard private keys, TLS
  certificates and keys).
- Correct enforcement of security policy: ACLs, NAT, SPD, uRPF, DDoS filter,
  classifiers.
- Memory of the VPP process and of co-located tenants (memif peers, VMs,
  host-stack applications).
- Host integrity. VPP runs privileged with direct device access, so code
  execution in VPP usually means host compromise.

## 4. Areas warranting focused review

Most likely to contain exploitable bugs, in rough priority order:

1. Header parsing in input nodes (`*_input`, `*-local`, `*_decap`) that trusts
   length or offset fields from the packet without checking
   `b->current_length`, especially in multi-buffer chains and after
   `vlib_buffer_advance`.
2. IPv4/IPv6 reassembly (`src/vnet/ip/reass/`) and any feature with its own
   fragment handling. Watch for overlap handling, resource limits and timeouts.
3. TLV/option walkers: IPv6 extension headers, TCP options, IKEv2 payloads,
   DHCP options, DNS name decompression (pointer loops), LLDP/CDP TLVs,
   IS-IS/OSPF/BGP attributes, GENEVE options, SRH segments, NSH metadata,
   IPFIX/flowprobe.
4. Crypto paths: `src/vnet/ipsec`, `src/vnet/crypto`, `src/crypto_engines`,
   `src/plugins/wireguard`, `src/plugins/ikev2`, TLS engines, `quic*`.
5. Stateful tables with attacker-driven insertion: NAT, ACL sessions, CNAT,
   TCP, neighbor/ARP/ND learning, bihash usage. Check limits, eviction, and
   hash-flood resistance.
6. Shared-memory consumers: memif, vhost-user, svm FIFOs, session layer
   message queues.
7. `format_*` / trace functions that decode packet bytes.
8. Network-facing management services: `http`, `http_static`, `prom`, `ssh`.

## 5. Out of scope

- Bugs reachable only through the binary API, CLI, startup config, plugin
  loading, or local root access (see 2.3).
- `test/`, `extras/` (except `extras/libmemif`, which handles untrusted peer
  data), `docs/`, `build-root/`, packaging, and developer tooling.
- Features marked experimental or development in `FEATURE.yaml` remain in
  scope if they parse dataplane input, but issues in them may get lower
  priority.
- Debug-only code paths (`CLIB_DEBUG`, `ASSERT`) unless reachable in release
  builds.
- Volumetric DoS that simply saturates link or CPU capacity without amplifying
  cost or exhausting a finite resource.
- Vulnerabilities in third-party libraries (DPDK, OpenSSL, mbedTLS, picotls,
  quicly, rdma-core, libssh, …) unless VPP misuses their APIs.

## 6. Reporting

Report security issues privately to **security@lists.fd.io**, following
`SECURITY.md` and `docs/aboutvpp/security/tsc_vulnerability_management_v2.rst`.
