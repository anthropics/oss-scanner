# Threat model

## What proxify is
proxify is an intercepting proxy for security testing. It listens for HTTP and SOCKS5 clients (`-http-addr`, default `127.0.0.1:8888`; `-socks-addr`, default `127.0.0.1:10080`), decrypts TLS with a CA it generates, logs every exchange, and can filter, block, rewrite and mirror traffic with DSL rules. It also runs as a reverse proxy (`-reverse`), a transparent proxy (`-transparent`), and a local DNS server (`-dns-addr`, `-dns-mapping`). The repository ships side tools that work on its logs: `replay` (resend captured traffic), `mitmrelay` (TLS-inspecting TCP relay), and `swaggergen` (OpenAPI from captured traffic).

## Where untrusted input comes from
- Upstream servers: every response proxify relays and logs, over HTTP/1.1, HTTP/2, WebSocket, gRPC and raw TCP, including compressed bodies (gzip, deflate, brotli, zstd), TLS handshakes and certificates.
- Clients of the listeners: anyone who can reach the HTTP, SOCKS5 or DNS listener, including on a shared network when the operator binds a non-loopback address. Their requests, CONNECT targets, SNI values, `Host` headers, SOCKS5 commands, protocol sniffing in transparent mode, and DNS queries are untrusted until `-auth` and `-allow`/`-deny` have been applied.
- Web pages loaded through the proxy by the operator's browser: they can send requests to proxify's own address and its control page (`/cacert` and the embedded static page in `proxy.go`).
- Log folders and JSONL, HAR or YAML exports read by `replay` and `swaggergen`, since captures are often shared between people.

Trusted: the operator's flags and config directory, DSL rules (`-request-dsl`, `-response-dsl`, `-request-match-replace-dsl` and the rest), upstream proxies, the export config (`-export-config`) and its Elasticsearch and Kafka credentials, client certificates, and the generated CA once it is on disk.

## What matters most
- Listener access control (`auth.go`, `listener.go`, `self.go`, `socket.go`): `-auth` must apply to every way into the HTTP and SOCKS5 listeners, including CONNECT, plain HTTP, WebSocket upgrades, transparent mode and reverse mode. `-allow`, `-deny` and `-passthrough` must hold for every destination form: IP literals, IPv6, decimal and other unusual IP encodings, DNS names that resolve to a denied range, and redirects. Any way to use proxify as an open proxy, or to bypass these lists, is in scope.
- The CA and certificate minting (`pkg/certs`): the CA private key must never be readable by clients or served anywhere, only the certificate. Minted leaf certificates must not let a client or upstream server obtain a certificate valid for names it did not ask for, or a certificate with CA rights.
- TLS to exporters: the Elasticsearch exporter must verify its server unless the export config turns that off (`insecure-skip-verify`), so captured traffic and export credentials do not go to an impostor.
- Self-requests and the control page: a page loaded through the proxy must not be able to reach proxify's own listener in a way that loops, reads logs, changes behaviour, or triggers actions on the operator's machine.
- Logging and exports (`pkg/logger`: file, JSONL, HAR, YAML, Elasticsearch, Kafka): traffic content must not escape its record, choose file paths outside the output directory (`-output`, `-store-response`), inject into HAR or YAML structure, or reach exporters with the operator's export credentials going anywhere else.
- Credentials passing through: `Proxy-Authorization` sent to proxify must not be forwarded to upstream servers or logged in clear where the operator did not ask for it; upstream proxy credentials and client certificates must only go to their intended host.
- Resource limits: slowloris clients, large or endless bodies, decompression bombs, HTTP/2 stream floods, and connection floods must not exhaust memory, file descriptors or goroutines. Note that `-max-size` only limits exported data, not what is held in memory.
- DNS server (`pkg/localdns`): it must only answer as configured, must not become an open resolver for amplification when bound publicly beyond what forwarding implies, and must handle malformed queries safely.
- Side tools: `replay` must not resend traffic to hosts other than those in the capture and the operator's rules, and `replay`, `swaggergen` and `mitmrelay` must parse hostile log folders without path traversal, code execution, or unbounded memory use.

## Less important or out of scope
- Test files, `static/` assets, and example captures.
- Anything the operator explicitly sets up: binding listeners to public addresses without `-auth`, trusting the generated CA in their browser, DSL rules that rewrite traffic, `-passthrough` domains, and upstream proxies they configured.
- Vulnerabilities in martian, the Go standard library or other dependencies with no proxify-specific path to reach them.
- Seeing and recording decrypted traffic, which is proxify's purpose.
- Upstream TLS certificates are not verified by design (`proxy.go`, `socket.go`), as in most testing proxies; do not report that on its own.

## How to exercise it
- `proxify`, `replay`, `mitmrelay` and `swaggergen` are in `/usr/local/bin`. There is no network, so run hostile upstream servers inside the container.
- Example: start a local HTTPS server, run `proxify -http-addr 127.0.0.1:8888 -output /tmp/logs`, then send traffic through it with `curl -x http://127.0.0.1:8888 -k https://127.0.0.1:8443/`.
- The CA is written under the config directory (`-config-directory`, default `~/.config/proxify`) on first start.

## Severity
- Critical: code execution on the proxify host caused by an upstream server, a listener client, a web page loaded through the proxy, or a log folder given to a side tool; disclosure of the CA private key.
- High: bypass of `-auth`, or of `-allow`/`-deny`, that lets an outsider use proxify as an open proxy or reach denied networks; a minted certificate valid for names or uses that were not requested; file write outside the output directory; operator credentials (export, upstream proxy, client certificate, `Proxy-Authorization`) sent to an unintended host.
- Medium: a remote crash, hang, or unbounded memory, descriptor or goroutine use; exporter TLS checks lost; log or export record injection; a web page driving proxify's own listener or control page.
- Low: injection into console output; misleading but harmless log content; information leaks without credentials or key material; issues needing an unusual flag combination with no realistic use.
