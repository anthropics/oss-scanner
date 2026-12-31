# Conky: threat model and severity guide

Conky is a system monitor written in C++20 with a Lua configuration. It draws text and graphs on an
X11 or Wayland desktop, and can also write to a terminal, a file or a built-in HTTP server. It runs
as the desktop user for the whole session, and updates every second or so without any user action.
Besides local system statistics, it fetches and displays data from many network services, so a
hostile server or a hostile peer on the network can feed it input repeatedly and unattended.

## What this project does and where untrusted input enters

The user's configuration (`conky.conf`, and the Lua scripts it loads) is **trusted**: it is a Lua
program and can run shell commands by design. The hosts it names are the user's choice, but **what
those hosts send back is not trusted**. Several protocols below are plain text without TLS, so a
network attacker can also stand in for the server.

- **HTTP and RSS clients**: `src/data/network/ccurl_thread.cc` (`$curl`), `rss.cc` and `prss.cc`
  (`$rss`, parsed with libxml2), and `$github_notifications` in `src/common.cc`. Response bodies,
  headers and redirects are untrusted. The GitHub token must not leak to another host or into logs.
- **Mail**: the IMAP and POP3 clients in `src/data/network/mail.cc` (server replies), and the local
  mbox and maildir readers in `mail.cc` and `mboxscan.cc` (senders, subjects and headers are written
  by whoever sent the mail).
- **IRC**: `src/data/network/irc.cc`. Nicknames and messages come from anyone in the channel, and are
  handled on a separate thread from the one that draws.
- **Raw sockets**: `$read_tcp`, `$read_udp` and `$tcp_ping` in `src/data/network/read_tcpip.cc`.
- **Daemon clients that can point at another host**: apcupsd (`src/data/hardware/apcupsd.cc`),
  hddtemp (`src/data/hardware/hddtemp.cc`), MPD (`src/data/audio/mpd.cc` and the bundled
  `libmpdclient.cc`) and MySQL (`src/data/mysql.cc`). Lengths, framing and field parsing are in scope.
- **HTTP server**: `src/output/display-http.cc`, on libmicrohttpd. When enabled, it listens on all
  interfaces without authentication. Requests are untrusted, and so is the text placed in the page:
  it must be HTML-escaped. The server thread runs alongside the drawing thread.
- **Strings from nearby or local parties**: Wi-Fi network names (`src/data/os/linux.cc`,
  `src/data/network/net_stat.cc`), media metadata from the players in `src/data/audio/`, process
  names and command lines of other users (`src/data/top.cc`, `src/data/os/linux.cc`), journal entries
  and iCalendar files.
- **The text pipeline**: everything above ends up in fixed-size buffers (`text_buffer_size`,
  `max_user_text`) and passes through `src/conky.cc`, `src/content/` (scrolling, combining, templates,
  specials) and an output backend. Conky marks drawing commands in this text with the byte `\x01`
  (`SPECIAL_CHAR`), so untrusted text that contains that byte is an interesting case.

## Components that matter most / least

- Most important: the network clients in `src/data/network/`, `apcupsd.cc`, `hddtemp.cc`, the MPD
  client, the HTTP server, and the buffer handling in `src/conky.cc`, `src/common.cc` and
  `src/content/`. Data races between callback threads (`src/update-cb.hh`) and the drawing thread
  are in scope when they can corrupt memory.
- Also in scope: `src/data/os/`, `src/data/proc.cc`, `src/data/top.cc`, `src/data/exec.cc`,
  `src/lua/`, and the Lua bindings in `lua/`.
- Lower priority: `/proc` and `/sys` content that only the kernel or root controls, and the X11 and
  Wayland servers, which are trusted.
- Out of scope: `3rdparty/`, `tests/`, `web/`, `extras/`, `doc/`, `appimage/`, `cmake/` and system
  libraries, except where Conky misuses them. `src/data/audio/libmpdclient.cc` is a bundled copy that
  Conky maintains, and is in scope.

## How to exercise it

Two builds are prepared, both with the optional network, desktop and Lua features enabled:

- `/src/build`: gcc, RelWithDebInfo.
- `/src/build-asan`: gcc, ASan + UBSan + `_GLIBCXX_ASSERTIONS`. Use `ASAN_OPTIONS=detect_leaks=0`
  unless you are looking for leaks.

`conky-ctest /src/build` (or `/src/build-asan`) runs the whole test suite under Xvfb; extra arguments
go to `ctest`. To run some of the unit tests directly, use `/src/build/tests/test-conky "[security]"`.

No display is needed to test a parser. Point Conky at a small fake server on localhost, print to the
terminal, and stop after a few updates:

```
cat > /tmp/t.conf <<'EOF'
conky.config = { output_backend = 'console', update_interval = 1, total_run_times = 5 }
conky.text = [[${curl http://127.0.0.1:9000/ 1}]]
EOF
ASAN_OPTIONS=detect_leaks=0 /src/build-asan/src/conky -c /tmp/t.conf
```

Set `output_backend = 'http'` and `http_port` to test the server. `doc/variables.yaml` and
`doc/config_settings.yaml` document every variable and setting.

Some network features are off by default in CMake (curl, RSS, IRC, HTTP, MySQL, Wi-Fi), but
distributions turn many of them on: Arch, Fedora and Debian's `conky-all` ship curl, RSS and Wi-Fi
support, and `conky-all` also ships IRC. Please rate all of them as if enabled, and say in the report
which build option and which configuration the bug needs.

## How we rate severity

- **Critical**: code execution, or a memory write whose content or size the attacker controls,
  triggered by a remote party in a plausible configuration. This includes untrusted data reaching a
  shell, the Lua interpreter or Conky's own variable parser (`${exec ...}`) through a variable that is
  not documented to parse it.
- **High**: other memory corruption (out-of-bounds write, use-after-free, double free) reachable from
  a remote server, a network peer, an HTTP client, mail content or a Wi-Fi network name; the same from
  another local user; disclosure of credentials (mail passwords, the GitHub token) or of process
  memory to a remote party.
- **Medium**: a remote party can crash or hang Conky, or make its memory grow without bound;
  out-of-bounds reads that are not disclosed; script injection into the HTTP page.
- **Low**: crashes that need malformed kernel, X11 or Wayland data; display glitches or spoofed
  colours from untrusted text; leaks that do not grow; undefined behaviour with no practical effect.

## Please avoid reporting

- Anything that needs control of the configuration or its Lua scripts, including a crash caused only
  by an odd configuration value.
- Variables that are documented to run or parse what they are given: `$exec` and its variants,
  `$execp`, `$execpi`, `$texecpi`, `$catp`, `$eval` and `$lua_parse`.
- IMAP, POP3 and IRC lacking TLS, and the HTTP server lacking authentication or listening on all
  interfaces. These are known limitations. Bugs that a network attacker can reach because of them are
  in scope.
- Leaks reported only at exit, and leaks inside Cairo, fontconfig, X11 or Lua libraries.
- Style, compiler warnings, missing tests or missing documentation.

## Patches and reproducers

- Include the exact configuration, the script or bytes that act as the remote party, and the full
  sanitizer output from `/src/build-asan/src/conky`.
- Keep patches minimal and in the existing style (`.clang-format`, Google C++ style, C++20). If the
  same mistake appears in several variables, list the other places in the report.
- Add a Catch2 test in `tests/` when the bug is in a function that can be tested alone.
- Use a Conventional Commits subject, for example `fix(rss): bound the item title copy`.
