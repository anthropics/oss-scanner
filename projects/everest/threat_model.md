# Threat model

## What this project does and where untrusted input enters

EVerest is the firmware stack of an EV charging station (AC and DC). It runs on embedded Linux inside the
charger. A `manager` process starts one process per module; modules talk to each other only over MQTT through
the framework (`lib/everest/framework`), wired together by a configuration YAML. A charger is unattended,
installed in public places, connected to the grid and to a vehicle, and usually reachable from a backend over
the internet.

Attackers, most exposed first:

1. **The vehicle, or anything plugged into the charging connector.** No authentication is needed to reach
   this surface; physical access to a public charger is enough.
   - SLAC (ISO 15118-3), raw HomePlug Green PHY Ethernet frames: `lib/everest/slac`, `modules/EVSE/EvseSlac`.
   - SDP (UDP) and V2GTP over TCP or TLS, with EXI-encoded messages for DIN SPEC 70121, ISO 15118-2 and
     ISO 15118-20: `lib/everest/iso15118`, `lib/everest/cbv2g` (EXI codec), `modules/EVSE/Evse15118D20`.
   - The TLS server and its certificate handling, including OCSP stapling and `status_request_v2`:
     `lib/everest/tls`.
   - Plug and Charge: contract certificate chains and signed messages sent by the vehicle:
     `lib/everest/evse_security`, `modules/EVSE/EvseSecurity`.
   - Internet value-added services, which forward vehicle traffic: `modules/EVSE/Iso15118InternetVas`.
2. **The network between charger and backend, and the backend (CSMS) itself.** OCPP 1.6, 2.0.1 and 2.1 as
   JSON over WebSocket: `lib/everest/ocpp`, `modules/EVSE/OCPPmulti`. A network attacker is fully untrusted,
   in particular on security profiles without TLS. An authenticated CSMS is the operator's backend and may
   legitimately configure the charger, start and stop transactions, and trigger firmware updates and log
   uploads. It must still not be able to corrupt memory, run commands, read or write files outside the
   documented behavior, bypass firmware signature checks, or extract private keys. Relevant code paths include
   message parsing and validation, the device model and its SQLite storage, certificate installation
   and signing requests, smart charging profiles, and the firmware and diagnostics scripts in
   `modules/Misc/System` and `modules/Misc/Linux_Systemd_Rauc`, which receive URLs and file names from the CSMS.
3. **Users at the charger.** RFID and NFC tokens (`modules/HardwareDrivers/NfcReaders`), authorization and
   reservation handling (`modules/EVSE/Auth`), the local allowlist, payment terminals.
4. **Field buses and peripherals.** Modbus, serial and CAN devices such as power meters, power supplies,
   isolation monitors and board support packages (`modules/HardwareDrivers`, `modules/Misc/SerialCommHub`,
   `lib/everest/io`). They sit inside the enclosure, so an attacker needs to open or replace hardware.
5. **Local network clients of the APIs.** `modules/API/RpcApi` (JSON-RPC over WebSocket, bound to `lo` by
   default, without authentication) and `modules/API/EVerestAPI` (MQTT topics), and EEBUS
   (`modules/EnergyManagement/EEBUS`).

Trusted: the MQTT broker and every process that can connect to it, the configuration files, the file system,
the manager's command line and environment, and the build system. A module that is able to publish to MQTT
is inside the trust boundary; a module misbehaving towards another module is a robustness bug, not a
vulnerability, unless external input from the list above can trigger it.

## Components that matter most / least

Most important:

- `lib/everest/iso15118`, `lib/everest/cbv2g`, `lib/everest/slac`, `lib/everest/tls` and the modules built on
  them (`Evse15118D20`, `EvseSlac`).
- `lib/everest/ocpp` and `modules/EVSE/OCPPmulti`.
- `lib/everest/evse_security` and `modules/EVSE/EvseSecurity`: certificate stores, chain validation, OCSP,
  private key handling.
- `modules/Misc/System`, `modules/Misc/Linux_Systemd_Rauc`: firmware download, signature verification and
  installation, log upload. Shell scripts are in scope.
- `modules/EVSE/EvseManager` and `modules/EVSE/Auth`: the charging state machine and authorization. A logic
  flaw that lets external input energize the connector without authorization, charge without a transaction,
  or exceed the negotiated or configured current and voltage limits is in scope.
- `lib/everest/framework`: configuration and message handling shared by every module.

In scope, lower priority: hardware drivers, the API modules, `modules/EnergyManagement`,
`applications/pionix_chargebridge`, `applications/cbv2g_json_wrapper`, the Rust and JavaScript bindings.

Out of scope:

- EV-side and simulation code: `modules/EV`, `modules/Simulation`, `modules/Testing`, `modules/BringUp`,
  `modules/Examples`. It is used for development and test benches, not shipped in chargers.
- Tests, test tooling and developer tools: every `tests/` directory, `applications/utils`,
  `applications/devrd`, `applications/everest_dev_tool`, `applications/dependency_manager`,
  `applications/containers`, `.ci`, `.devcontainer`, `docs`.
- The development PKI generated at configure time into `config/certs` and the sample configurations under
  `config/`: weak keys, default passwords and permissive settings there are intended.
- Third-party dependencies fetched at configure time (see `dependencies.yaml`), unless EVerest uses them
  incorrectly. The OpenSSL patch in `lib/everest/tls` is EVerest's own and in scope.
- `modules/Misc/Setup` is a privileged commissioning helper that is documented as not for normal operation.

## How to exercise it

The image holds a Debug build in `/src/build`, installed to `/src/build/dist`. Rust modules, EEBUS and
`modules/BringUp` are not built.

- Unit tests: `cd /src/build && ctest -N` lists them, `ctest -R <regex> --output-on-failure` runs a subset.
  Test names differ from build targets.
- A complete simulated charger: `/src/build/run-scripts/` has one script per configuration, for example
  `run-sil.sh` (AC), `run-sil-dc.sh` and `run-sil-dc-d20-iso2-tls-pnc.sh`. They need an MQTT broker on
  localhost:1883; start the installed one with `mosquitto -d`. ISO 15118 needs an interface with an IPv6 link-local
  address; without network, create one first: `ip link add v2g0 type dummy && ip link set v2g0 up`. The
  smoke tests in `tests/core_tests/smoke_tests.py` show how a charging session is started. The simulated EV (`modules/EV`) drives the EVSE side over the loopback interface, which
  is the easiest way to reach the ISO 15118 and SLAC code with real messages.
- Integration tests: `. /src/build/venv/bin/activate && /src/tests/run-tests.sh core`; `tests/README.md`
  lists the suites. `tests/ocpp_tests` contains a Python CSMS that speaks OCPP to the charger.
- Parsers are best reached directly through the libraries: the EXI codec in `lib/everest/cbv2g`, message and
  state handling in `lib/everest/iso15118/test`, OCPP message handling in `lib/everest/ocpp/tests`.
  `applications/cbv2g_json_wrapper/tests/test_din_fuzz.cpp` is an example of a small fuzz driver.
- Rebuild one target with `cmake --build /src/build --target <module>`. Sanitizer builds work with
  `-DCMAKE_CXX_FLAGS="-fsanitize=address,undefined"` in a second build directory.

## How we rate severity

- **Critical**: code execution, memory corruption that is plausibly exploitable, command injection or
  arbitrary file write reachable from the vehicle side (attacker class 1) or from the network without
  authenticating as the CSMS. Bypass of firmware signature verification. Disclosure of private keys to any
  external party. Energizing the connector, or exceeding current or voltage limits, triggered by external
  input in a way that defeats the safety logic.
- **High**: the same memory corruption, injection or file write when it needs an authenticated CSMS or a
  certificate the attacker must first obtain. Authorization bypass (free charging, charging on another
  user's token or contract, session hijack). Certificate chain, OCSP or signature validation flaws. Out of
  bounds reads that leak memory to the vehicle or the network.
- **Medium**: denial of service reachable from classes 1 to 3 that persists beyond the attacker's own session:
  a crash of a module (the manager then shuts the whole charger down), a deadlock, resource exhaustion, or
  corrupted persistent state that survives a restart. Falsified metering or transaction data.
- **Low**: denial of service that affects only the attacker's own charging session or needs a malicious
  peripheral inside the enclosure (class 4). Issues in the API modules that need a local network or MQTT
  client. Information leaks without security impact.

A memory safety bug without a demonstrated exploit is rated by where it is reachable from, not capped.
Undefined behavior that no external input can reach is a bug report, not a vulnerability.

## Anything to leave alone

- Missing authentication or TLS on the MQTT broker, on `RpcApi` and on the EVerest API topics. Both are
  documented and are deployment decisions of the integrator.
- OCPP security profile 0 and 1 running without TLS, and the absence of TLS in DIN SPEC 70121 and in
  ISO 15118-2 external payment sessions. The standards define them this way.
- Weaknesses that are inherent to SLAC, ISO 15118 or OCPP as specified, unless EVerest's implementation
  makes them worse.
- Behavior that needs a modified configuration file, manifest, or local root access.
- Compiler warnings, style issues and findings in code listed as out of scope above.
