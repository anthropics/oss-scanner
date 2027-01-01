# Threat model

## What this project does

openHAB Add-ons is the main collection of extensions for the openHAB home automation platform: about 500 bindings for devices and cloud services, plus system integrations (`org.openhab.io.*`), automation languages, persistence services, transformations and voice services. Each directory under `bundles/` is an independently installable OSGi bundle.

Users install only the add-ons they need, so an issue normally affects only installations that use that add-on. All installed add-ons run without a sandbox in the same JVM as openHAB Core, with the privileges of the openHAB process. A compromised add-on therefore means a compromised openHAB server, including stored device and cloud credentials and control over locks, alarms and other connected equipment.

## Who is untrusted

- Any client that can reach the openHAB HTTP port. Several add-ons register their own servlets there (webhooks, OAuth callbacks, camera streams, device callbacks). openHAB Core's authentication filter covers the REST API only, so each servlet has to authenticate or restrict its callers itself.
- Remote clients whose requests arrive through a user's reverse proxy or through openHAB Cloud (`org.openhab.io.openhabcloud`), including the webhooks it relays. These can come from the internet.
- Hosts on the local network, including compromised or spoofed devices. They can answer discovery (mDNS, SSDP/UPnP, UDP broadcast) without any user action, connect to ports opened by add-ons, and send arbitrary responses to polling add-ons.
- Data from cloud services, message brokers and feeds, for example MQTT messages, calendar entries, e-mails, chat messages, RSS and XML documents, and downloaded files and archives.
- Radio and bus peers such as Bluetooth devices, where an add-on parses what they send.
- Authenticated openHAB users without the `administrator` role, toward administrator-only functions.

Administrators are trusted, as are the files in the openHAB configuration directory and the host itself.

## Where to look first

The repository is large. Please prioritize in this order:

1. Code that accepts inbound connections: servlets, JAX-RS resources, and add-ons that open their own TCP, UDP or WebSocket listeners. Search for `HttpServlet`, `@HttpWhiteboardServletPattern`, `HTTP_WHITEBOARD_SERVLET_PATTERN`, `ServerSocket` and `DatagramSocket`. Examples are `io.mcp`, `io.hueemulation`, `io.homekit`, `io.neeo`, `io.metrics`, `binding.ipcamera`, `binding.httphook`, `binding.gpstracker`, `binding.homekit`, `binding.dahuadoor`, `binding.shelly` and `binding.ring`.
2. Code that starts processes or evaluates expressions, where untrusted data might reach a command line, a script or a template: `binding.exec`, `transform.exec`, `binding.network`, `transform.jinja` and the `automation.*` scripting add-ons.
3. Discovery code, because it processes unsolicited network data before a user has configured anything.
4. Parsers for device and cloud data: XML (external entities), archives (path traversal), binary protocols, and any file path, URL or SQL statement built from external values (`persistence.jdbc`, `persistence.timescaledb`).
5. Handling of credentials and tokens: OAuth flows, TLS validation toward cloud services, and secrets that appear in logs, Thing properties or discovery results.

If the same flaw exists in several add-ons because of the same coding pattern, please send one report that lists all affected add-ons instead of one report per add-on.

## Build and tests

The image builds all modules with Java 21 through the CI script `.github/scripts/maven-build`, without static analysis, formatting checks and Karaf feature verification. All modules are installed in the local Maven repository and all tests are compiled. `MAVEN_ARGS` already contains the options for offline use, so a single add-on can be rebuilt and tested with:

```sh
./mvnw test -pl :org.openhab.binding.sonos
```

Add `-Dtest=ClassName` to run one test class. The OSGi integration tests under `itests/` run with `verify`, for example `./mvnw verify -pl :org.openhab.persistence.mapdb.tests`. Please work on single modules with `-pl`: the complete reactor has about 575 modules. If add-on B depends on a change in add-on A, run `install` for A first.

A few tests need more than an offline container offers. `DispatcherServletIntTest` in `binding.httphook` needs a resolvable host name (`echo "127.0.0.1 $(hostname)" >> /etc/hosts`). `UdpSenderServiceTest` in `binding.revogi` and `UpnpTests` in `io.hueemulation` need a network route. Their failures are not vulnerabilities.

There is no running openHAB instance in the image. Unit tests with mocked handlers, or a small Java harness against the compiled classes, are the best way to reproduce an issue. Real devices and cloud services are not available.

## How we rate severity

Rate by what an attacker gains on an installation that uses the add-on in its default or documented configuration, and state the required network position.

- Critical: an unauthenticated client that only needs to reach the openHAB HTTP port, or a relayed webhook, can execute code, read arbitrary files, or gain administrator control. Precedent: GHSA-c3px-f8cr-493c (unauthenticated XXE in the ipcamera servlet).
- High: code execution or arbitrary file write triggered by a device on the local network or by cloud or broker data; bypass of the `exec.whitelist`; disclosure of stored credentials or tokens to an unauthenticated client; unauthenticated control of security-relevant devices such as locks, alarms or garage doors. Precedent: GHSA-w698-693g-23hv.
- Medium: XXE, SSRF or limited file disclosure that requires a malicious host on the local network; an authenticated user exceeding their permissions; missing TLS validation toward a cloud service that exposes credentials. Precedents: GHSA-vcqg-wx36-5j6j, GHSA-fggq-pxrx-487g and GHSA-p8fj-254v-gp55.
- Low: denial of service limited to one add-on or Thing, secrets written to debug or trace logs, and hardening gaps without a demonstrated impact. A denial of service that takes down the whole openHAB process from a single unauthenticated request is medium.

## Not vulnerabilities

- Anything that requires administrator rights or write access to the openHAB configuration directory. Administrators can run scripts and install add-ons by design.
- By default, openHAB grants clients without credentials the `user` role, and that role may send commands to Items. This is documented behavior of openHAB Core, not a flaw in an add-on.
- Weaknesses of the protocol of a third-party device, such as unencrypted local communication or fixed keys, when the add-on has no secure alternative. The same applies to accepting self-signed certificates from devices on the local network.
- Bugs in openHAB Core, the web UIs, openHAB Cloud or third-party libraries. Report them here only if code in this repository makes them exploitable.
- Test code, test fixtures and example credentials in documentation.
