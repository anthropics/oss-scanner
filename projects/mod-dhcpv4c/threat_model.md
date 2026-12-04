# mod-dhcpv4c threat model

mod-dhcpv4c is the DHCPv4 client backend used by the prplWare gateway.
Untrusted input arrives as DHCPv4 replies from the internet-facing link.
A sender able to inject traffic on that link controls packet fields and
options presented to the client.

The module checks packet framing and lengths, parses reply fields and
options, and applies accepted replies to its DHCP state and lease data.
The lease data crosses the in-process module boundary to the DHCP manager,
where it can affect the gateway's WAN configuration.

The image retains the module source and build output under /src. Building
the module does not require running the DHCP manager or opening a socket.
