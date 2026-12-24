# Threat model

## Why this project is security-critical

RigPlane Core does not process documents or serve web pages. It keys physical
radio transmitters. A RigPlane server sits between network clients and a real
amateur radio transceiver, and its commands put that transmitter on the air:
frequency, mode, power, antenna tuner, and push-to-talk (PTT). Unauthenticated
remote control of a transmitter is a physical-safety and regulatory problem,
not only a software bug: a transmitter keyed by the wrong party, on the wrong
frequency, or stuck on transmit can interfere with other services and breach
the operator's licence conditions. Under the FCC Rules for the amateur
service (47 CFR Part 97), the licensee control operator is responsible for
all transmissions from the station; a station transmitted by anyone else -
or outside the control operator's privileges, bands, or identification
requirements - is a violation of those rules by the licensee. Unauthorised
remote keying therefore puts the operator's licence itself at risk, not just
the equipment. That is the impact to keep in mind when
rating severity below.

## What this project does and where untrusted input enters

RigPlane Core (Python package `rigplane`, repository
`rigplane/rigplane-core`) is the open-source core of RigPlane, a system for
remote control of amateur radio transceivers (Icom, Yaesu, Xiegu and others).
A server process on the operator's computer talks to the radio over USB/serial
(CI-V and vendor CAT protocols) or over the LAN (the Icom LAN UDP protocol,
rigctld backends), and exposes control to clients through three network
surfaces:

- **Web server and Web UI** (`src/rigplane/web/`, aiohttp-based, `WebServer`
  in `src/rigplane/web/server.py`): HTTP and WebSocket API plus the bundled
  Svelte UI. Binds `0.0.0.0:8080` by default. This is the main control path:
  WebSocket/HTTP requests become radio commands through
  `src/rigplane/web/handlers/` and the command dispatch in
  `src/rigplane/commander.py`, `command_map.py` and `src/rigplane/commands/`.
- **rigctld server** (`src/rigplane/rigctld/`, TCP, port 4532 by default): a
  Hamlib-compatible text protocol. Any client that can open the port can send
  protocol commands; the parser and handler are in `protocol.py` and
  `handler.py` there.
- **TCI server** (`src/rigplane/tci/`, WebSocket): the ExpertSDR TCI
  protocol, another client-facing control surface.

Other untrusted or semi-trusted input:

- **Frames received from the radio side**: CI-V/CAT parsing
  (`src/rigplane/civ.py`, `src/rigplane/_civ_rx.py`, backend protocol code)
  consumes byte streams that a compromised or malfunctioning device, or
  anything able to inject into the serial/LAN path, controls.
- **Audio paths**: Opus and WebRTC audio (`src/rigplane/audio*`,
  `src/rigplane/web/transport/`) decode network-supplied media.
- **DX cluster feed** (`src/rigplane/web/dx_cluster.py`): a telnet-style
  stream fetched from third-party servers and parsed/rendered for the UI.
- **Files loaded at runtime**: rig profiles and definitions (`rigs/`,
  `src/rigplane/rig_loader.py`, `src/rigplane/profiles*`), configuration and
  state files. Operators download and share rig profiles, so treat profile
  parsing as input handling, not as trusted code.
- **Backends that spawn helper programs**: the Hamlib bridge
  (`src/rigplane/hamlib_bridge.py`, `src/rigplane/backends/`) runs external
  tools; how client input reaches their arguments matters.

## Authentication model: the known assumption, stated plainly

The web control server currently has **no application-level authentication**.
A former `auth_token` option was removed; `WebConfig` now rejects a non-empty
token ("Application authentication was removed"). The rigctld and TCI servers
likewise do not authenticate clients. The documented deployment model is a
trusted LAN: any client that can reach the control ports is trusted to
operate the radio, in the same way Hamlib's own rigctld is deployed.

Please treat that as a stated design assumption, with these boundaries:

- Do **not** report "the control API has no authentication" by itself. It is
  the known deployment model, and severity ratings below already account for
  it.
- **Do** report anything that lets a party who cannot already reach the
  control ports gain control anyway: for example a web page in the operator's
  browser driving the local/LAN server (CSRF, DNS rebinding, missing origin
  checks on state-changing endpoints or WebSocket upgrades), protocol
  confusion between the surfaces, or parser bugs reachable before any trust
  decision.
- **Do** report anything that crosses from "radio control" into "host
  control": command execution, file read/write outside the radio domain, or
  path traversal on the machine running RigPlane. That boundary is never part
  of the design.
- Users do expose these servers beyond a LAN (port forwarding, VPNs,
  tunnels) despite the documentation. Rate findings against the default
  configuration as shipped, not against an idealised deployment.

## Components that matter most / least

Most important: the web server and its handlers (`src/rigplane/web/`), the
command dispatch path (`commander.py`, `command_map.py`, `commands/`,
`command_spec.py`), the rigctld and TCI servers, the transports and protocol
parsers (`transport.py`, `civ.py`, backend protocol code), profile/config
loading (`rig_loader.py`, `profiles_runtime.py`, `env_config.py`), and the
Hamlib bridge subprocess handling.

Less important but in scope: the bundled Web UI (a stored XSS in the UI runs
in the operator's browser with a live control session, so rate it as control,
not as cosmetic), the DX cluster and band-plan data handling, and the audio
pipeline.

Out of scope:

- **RigPlane Pro**: the closed-source product is a separate codebase and is
  not in this repository. Findings about Pro cannot be reproduced here.
- Physical access to the radio or to the host computer, and attacks that
  require the operator to deliberately install a malicious rig profile they
  authored themselves.
- Vulnerabilities in third-party dependencies themselves (report those
  upstream); how RigPlane *uses* a dependency is in scope.
- Test, QA and documentation tooling (`tests/`, `qa/`, `rigplane_testkit/`,
  `scripts/`) except where the same code ships in the installed package.

## How to exercise it

- The image built from the enrolment Dockerfile has the project installed in
  `/src/.venv` with all extras and the test suite available offline.
- Run the server against a simulated radio: the test suite ships fake radios
  (`tests/civ_fake.py` and the fixtures under `tests/`), and `tests/web/` and
  `tests/smoke/` show how to start `WebServer` and the rigctld server without
  hardware. Hardware and integration tests self-skip when no radio is
  attached.
- CLI entry point: `rigplane` (`rigplane.cli:main`); library entry points are
  `rigplane.web.server.WebServer` and `rigplane.rigctld.server`.
- Full test suite: `uv run pytest tests` from `/src`.

## How we rate severity

Rate against the default configuration (server bound to all interfaces, no
application authentication, trusted-LAN model as above).

- **Critical**: an attacker who can reach a control surface - or, worse, one
  who cannot but bypasses that boundary (browser-based attacks, rebinding) -
  gains either (a) arbitrary command/code execution or unrestricted file
  access on the host running RigPlane, or (b) unauthorised transmit control
  from a position the deployment model does not grant.
- **High**: unauthenticated transmit control (PTT keying, frequency/mode/
  power/tuner changes) reachable in a configuration where the operator has
  taken a documented step to restrict it; authentication or origin-check
  bypass on any surface; a crash or protocol bug that can leave a
  transmitter keyed (stuck PTT) after the client disconnects - a stuck
  transmitter is a safety and regulatory event, not a mere availability
  issue; stored XSS in the Web UI.
- **Medium**: denial of service that only disconnects clients or stops the
  server (no stuck transmit); receive-only control or radio state
  manipulation beyond the attacker's granted position; disclosure of
  configuration or credentials stored on the host (for example radio Wi-Fi
  credentials held for Icom LAN connections).
- **Low**: issues that require an already-authenticated or physically local
  position with no privilege gain, hardening suggestions, and minor
  information leaks (version banners, error text).

Where a finding is only reachable in a non-default configuration, say which
setting enables it and rate it one level lower unless the setting is common
in practice.
