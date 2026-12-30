# Threat model

## What httpx is
httpx is an HTTP probing toolkit. Given hosts, URLs, CIDRs or ASNs, it sends requests and reports what each server returns: status, title, server, technologies, TLS data, CDN, favicon hash, page type and more. It ships as a CLI (`cmd/httpx`) and as Go packages other tools import (`runner`, `common/httpx`). It runs on the operator's machine, often across very large target lists collected by other recon tools, and its output feeds further automation.

## Where untrusted input comes from
Every probed server is hostile, and so is every server a redirect leads to:
- HTTP responses over HTTP/1.1, HTTP/2 and pipelining (`common/httpx`): status line, headers, chunked and compressed bodies (`encodings.go`), body size, redirects (`-follow-redirects`, `-follow-host-redirects`, `-max-redirects`), CSP headers parsed for domains (`csp.go`), and titles, favicons and body text read for matching and extraction.
- TLS handshakes and certificates, including the zcrypto path (`tls.go`, `ztls_proxy.go`) and `-tls-impersonate` impersonation.
- Content analysed for detection: technology fingerprints (wappalyzergo, `-tech-detect`), WordPress detection (`-wordpress`), the knowledge base and page classifier (`-knowledge-base`, `-filter-page-type`), CPE mapping, vhost and websocket checks, and the visual recon clustering behind `-store-vision-recon-cluster`.
- Pages rendered in Chrome for `-screenshot` and `-tech-detect-runtime` (`runner/headless.go`, `runner/runtime_collector.go`): their scripts run in the same tab as httpx's evidence collection, and they can navigate, redirect and hang.
- DNS answers for target hosts, which pick the IPs probed (`-probe-all-ips`) and the CDN result.
- Input files in `-input-mode burp` format, since traffic exports are often shared by other people.
- Resume files (`runner/resume.go`) when they come from someone else.

Trusted: the operator's flags and config, target lists, the raw request file (`-request`), secrets and auth config (`-secret-file`, `-auth-config`), custom fingerprints (`-custom-fingerprint-file`), page-type models given with `-page-type-model`, JavaScript given with `-javascript-code`, matcher and filter DSL, and result database settings.

## What matters most
- Credentials: secrets from `-secret-file` (`common/authprovider`: basic, bearer, cookie, header and query auth), client certificates (`-client-cert`, `-client-key`), proxy credentials, the PDCP API key (`-auth-config`, `internal/pdcp`) and result database connection strings must only go where they are scoped. Auth sent to another host after a redirect, to a host that matches a domain rule only loosely, or to a probed server through a header it reflects is in scope.
- File writes from target data (`-store-response`, `-store-response-dir`, `-screenshot`, `runner/runner.go`): the stored-response and screenshot folders are named after the host of the final URL, which a redirect or a hostile `Host` value can choose. Path traversal, writes outside the chosen directory, and overwriting index or unrelated files are in scope.
- Result databases (`internal/db`: PostgreSQL, MySQL, MongoDB): response data must never become SQL or a MongoDB operator, whatever a server puts in headers, titles, bodies or technology names.
- Output formats (`runner/csv_row.go`, `runner/md_output.go`, JSON): CSV formula injection through any field, Markdown that breaks the table or injects links, and JSONL record injection.
- Parsing and resource limits: decompression bombs, endless chunked bodies, slow servers, redirect loops, huge headers, and hostile certificates must stay inside the size, time and redirect limits the operator set (`-response-size-to-read`, `-response-size-to-save`, `-timeout`, `-max-redirects`). One host must not stall the whole run.
- Headless Chrome (`-screenshot`, `-tech-detect-runtime`): a page must not read local files, reach the DevTools endpoint, tamper with the evidence httpx collects to fake results for other hosts, or keep running after its timeout.
- Listeners: the `-http-api-endpoint` settings endpoint (`runner/apiendpoint.go`) has no authentication, and the metrics port (`-metrics-port`) serves run statistics. Either one being reachable from probed hosts or rendered pages, or the settings endpoint accepting values that crash or wedge the run, is in scope.
- Library use: options, auth and per-host state must not leak between runner instances in one process.

## Less important or out of scope
- `cmd/functional-test`, `cmd/integration-test`, `internal/testutils`, `integration_tests`, `examples`, `scripts`, and test data.
- Anything the operator explicitly allows: probing internal hosts they listed, the raw request file, `-javascript-code` JavaScript, `-headless-options` browser flags, custom fingerprints, exposing `-http-api-endpoint` or `-metrics-port` on a public address, and turning on unsafe raw requests.
- Vulnerabilities in Chrome, go-rod, zcrypto, wappalyzergo or other dependencies with no httpx-specific path to reach them.
- Probe traffic httpx is meant to send, such as following redirects the operator enabled.

## How to exercise it
- `httpx` is in `/usr/local/bin`, and `chromium` is on PATH. httpx adds `--no-sandbox` by itself when it runs as root, so `-screenshot` and `-tech-detect-runtime` work in this container without extra flags.
- Serve a hostile server from inside the container and probe it, for example `echo http://127.0.0.1:8000 | httpx -status-code -title -tech-detect -follow-redirects -store-response -store-response-dir /tmp/out -json`.
- `-knowledge-base` and `-filter-page-type` download a page-type model unless `-page-type-model` names a local one, so expect that download to fail offline.

## Severity
- Critical: code execution on the httpx host caused by a probed server, a Burp input file, or a resume file.
- High: file write or overwrite outside the output directory; SQL or MongoDB injection into the result database; `-secret-file` secrets, client certificates, the PDCP key or proxy credentials sent to a host the operator did not scope them to; local file read or DevTools access from a rendered page.
- Medium: a server-triggered crash, hang, or unbounded memory or disk use that stops or stalls a run; results for one host faked by another host; CSV formula injection; abuse of `-http-api-endpoint` or `-metrics-port` from a probed host or rendered page; state leaking between runner instances.
- Low: Markdown or terminal escape injection; misleading but harmless output; information leaks with no credential exposure; issues needing an unusual flag combination with no realistic use.
