# Threat model: FreeSWITCH

## What this project does

FreeSWITCH is a C telephony platform: a SIP server, registrar, B2BUA, media server, conference bridge
and WebRTC gateway. It is typically deployed on the public Internet with SIP (UDP/TCP/TLS/WS/WSS), RTP
media ports and WebSocket ports open to anyone. One process carries every call on the machine, so a crash,
hang or deadlock drops all calls at once.

The core lives in `src/` (`switch_*.c`); features are loadable modules in `src/mod/<category>/<module>/`.
SIP parsing itself is done by sofia-sip, a separate project scanned on its own; this scan covers
FreeSWITCH's own code, including how it uses sofia-sip, spandsp, libks and signalwire-c.

## Where untrusted input enters

- **SIP** through `mod_sofia` (`src/mod/endpoints/mod_sofia/`): every request and response a peer sends,
  including REGISTER, INVITE, re-INVITE, SUBSCRIBE/NOTIFY, MESSAGE, INFO, REFER and their headers, much of it
  handled before digest authentication. The sample `external` profile (port 5080) takes calls without
  authentication.
- **SDP** offer/answer in `src/switch_core_media.c`: codecs, crypto attributes, DTLS fingerprints, ICE
  candidates, RTCP and media options.
- **Media** from any host that reaches an RTP port (ports are allocated from a predictable range):
  RTP, RTCP and its feedback messages, SRTP, DTLS, STUN/ICE (`src/switch_rtp.c`, `src/switch_stun.c`),
  the jitter buffer (`src/switch_jitterbuffer.c`), RFC 2833 DTMF, RED/FEC, header extensions, audio codec
  decoders (`src/mod/codecs/`), video depacketizers and decoders (`src/switch_vpx.c`,
  `src/mod/applications/mod_av/`, `src/mod/codecs/mod_openh264/`), T.38 and fax/modem signals
  (`src/mod/applications/mod_spandsp/`), MSRP (`src/switch_msrp.c`).
- **WebSocket and JSON-RPC**: Verto (`src/mod/endpoints/mod_verto/`, ports 8081/8082 in the sample
  configuration) including messages before login, and SIP over WebSocket.
- **Other listeners**: `mod_skinny` (SCCP), `mod_rtmp`, `mod_event_multicast`, and the pre-authentication
  part of `mod_event_socket` (ESL, port 8021) and `mod_xml_rpc` (HTTP).
- **Values that flow on from the network**: caller ID, URIs, headers and user agents become channel
  variables, which reach the dialplan, variable expansion (`switch_channel_expand_variables()`), API and
  application arguments, SQL statements in the core and module databases, generated SIP headers and SDP,
  XML (directory, presence, CDRs) and JSON (events, CDRs).
- **Responses from configured servers**: `mod_xml_curl`, `mod_httapi`, `mod_http_cache`, `mod_curl`,
  `mod_cidlookup` and ENUM/DNS (`mod_enum`). Their URLs often contain caller-supplied values.
- **Media files and streams** opened by playback, recording and conferencing: `mod_sndfile`, `mod_av`,
  `mod_shout`, `mod_png`, `mod_imagick`, `mod_local_stream`, including files fetched from URLs.

## Components that matter most / least

Most important: `mod_sofia`, `src/switch_core_media.c`, `src/switch_rtp.c` and its helpers (STUN, DTLS,
jitter buffer, MSRP), `mod_verto`, the codec and video modules, `mod_spandsp`, `mod_conference`, variable
expansion and string helpers in `src/switch_channel.c`, `src/switch_utils.c` and `src/switch_xml.c`, and
the database paths in `src/switch_core_sqldb.c` and the modules.

In scope but lower priority: modules that only talk to servers the administrator configured, file format
modules, `mod_event_socket` and `mod_xml_rpc` after authentication.

Out of scope: third-party code vendored under `libs/` (`apr`, `libvpx`, `libyuv`, `stb`, `xmlrpc-c`,
`libsndfile`, `libscgi`) except where FreeSWITCH calls it incorrectly; the dependencies built in
`/usr/src/deps` (report those to their own projects); Windows and macOS-only code (`w32/`, `libs/win32/`,
`msvc/` directories); `tests/`, `docs/`, `htdocs/`, `fscomm/`, `scripts/`, `support-d/`, `web/`, `debian/`,
`docker/`; and the sample configuration in `conf/` as a source of findings (see below).

## Build and how to exercise it

The image builds the same modules as the Debian packages (the list `debian/bootstrap.sh` generates, in
`/src/modules.conf`), configured as `debian/rules` does, and installs to `/usr/local/freeswitch` with the
sample configuration (`conf/vanilla`) in `/usr/local/freeswitch/conf`. The one change to that configuration:
`vars.xml` sets the external SIP and RTP address to the local address instead of looking it up at
stun.freeswitch.org, which the offline scan cannot reach. Modules outside that list are not built. There is no sanitizer build; use `gdb` or `valgrind` to confirm a memory error.

- `/usr/local/freeswitch/bin/freeswitch -nonat -nf -nc` runs the server in the foreground; its log is
  `/usr/local/freeswitch/log/freeswitch.log`. `/usr/local/freeswitch/bin/fs_cli -x '<api command>'`
  talks to it over ESL (sample password `ClueCon`). The sample profiles listen on the local address
  (127.0.0.1 and ::1 when there is no other interface): `internal` on 5060 (authenticated calls), `external`
  on 5080 (unauthenticated), SIP over WebSocket on 5066 and 7443, Verto on 8081 and 8082, ESL on 8021.
- `sipp` is installed to send SIP scenarios; Python sockets work for RTP, STUN and WebSocket peers.
- `tests/unit/` holds unit-test programs built on the FST framework (`src/include/test/switch_test.h`):
  run one with `cd /src/tests/unit && ./switch_rtp`, or all of them with `./run-tests.sh`. `test_sofia`,
  `switch_sip`, `switch_rtp`, `switch_core_media` and `test_mod_verto` show how to drive SIP, media and Verto
  in-process. New tests can be added next to them and built with `make -C tests/unit <name>`.

## How we rate severity

- **Critical**: memory corruption that an unauthenticated remote peer reaches (SIP, SDP, RTP/RTCP, SRTP,
  DTLS, STUN, WebSocket, Verto, T.38, MSRP, SCCP) and controls well enough to plausibly gain code
  execution; untrusted network data reaching shell commands, API commands or dialplan applications;
  bypassing authentication for SIP registration or calls, Verto login, ESL or XML-RPC.
- **High**: any other memory corruption reachable from network input; a crash, abort, assertion failure,
  deadlock or hang of the whole process that one unauthenticated peer triggers with a small number of
  messages or packets; heap or stack memory disclosed to a peer; SQL injection from network input; CRLF or
  header injection that lets a peer forge SIP headers or SDP toward another party; placing calls through
  a gateway without authorization.
- **Medium**: a crash that needs a registered account or an established call; CPU, memory, file
  descriptor or port exhaustion from one peer that the configuration cannot bound; an out-of-bounds read
  that neither crashes nor discloses memory; memory corruption from responses of servers the
  administrator configured, or from media files.
- **Low**: anything that needs administrator access (ESL or XML-RPC credentials, `fs_cli`, API commands,
  configuration, dialplan or scripts in Lua, JavaScript, Python, Perl, Java or .NET), which already has full
  control by design; leaks bounded by one call.

Lower a rating by one level when the bug needs a module outside the default build
(`build/modules.conf.in`) or a setting the sample configuration does not use, and say which.

## Anything to leave alone

- Default credentials, keys, ACLs and TLS settings in the sample configuration (`conf/`): it is a
  demonstration configuration, not a deployment.
- Command execution that administrators configure on purpose: the `system` and `bgsystem` APIs and
  applications, `mod_tts_commandline`, scripting modules, ESL and XML-RPC `api` commands. Untrusted data
  reaching these unescaped is in scope.
- Leaks reported at shutdown or by the unit tests.
- Integer overflow on sizes above what the transport delivers, unless the report shows it reachable.
