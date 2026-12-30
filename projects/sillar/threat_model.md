# Threat model

## What Sillar is, and where untrusted input enters

Sillar is a web browser with its own engine, written in Rust without third-party crates. The untrusted input is
everything a page or a server can send: HTML, CSS, JavaScript, WebAssembly, SVG, images, fonts, audio, video, PDF, and the
network itself (TLS records and certificates, HTTP/1.1, HTTP/2, WebSocket, cookies). All of it is assumed hostile.

It is split into processes (`docs/ARCHITECTURE.md`):

- **Renderer**, one per site, sandboxed: parses, runs, lays out and paints pages. No network and no disk.
- **Media** and **GPU** processes, sandboxed: demuxing and decoding, and WebGL and compositing (GPU only on Windows).
- **Browser process**, not sandboxed: network, disk, permissions, windows. It must treat every message from the other
  processes as hostile, as if a renderer were already compromised.

This image builds the Linux version. The Windows version shares most of the code; Windows-only code (Schannel, Direct3D,
Media Foundation, AppContainer) cannot be exercised here, but findings from reading it are welcome.

## Components that matter most / least

- Most: the messages the browser process accepts from its children (`crates/protocol`, `crates/host*`,
  `crates/mediahost`, `crates/gpuhost`); the crates that may use `unsafe`, which are `sys`, `sys-ffi`, `sys-gpu`,
  `sys-capture`, `sys-devices`, `sys-jail`, `sys-a11y`, `arch` and `js-mem` (every other crate forbids it); the Linux
  sandbox (`crates/sys-jail`); TLS and certificate checks (`crates/tls`, `crates/crypto`, `crates/net`).
- Next: same-origin policy, CORS, CSP, cookies and site isolation (`crates/net`, `crates/host`, `crates/webapi*`); the
  JavaScript engine (`crates/js*`, an interpreter: there is no JIT) and `crates/wasm`; the signed updates
  (`crates/update`, `crates/updater`).
- Less: decoders and parsers in safe Rust (`crates/image`, `codecs`, `av1`, `vp8`, `opus`, `text`, `pdf`, `svg`,
  `html`, `css`). They run in a sandboxed process, so a panic there only takes down that page.
- Out of scope: `crates/xtask`, `bench`, tests, and the calls feature (WebRTC), which is switched off.

## How to exercise it

`/src/target/debug/sillar` runs without a display, but **never as root**: it refuses to start. The image has a regular
user for it, `browser`:

    su browser -c '/src/target/debug/sillar --headless --dump-text file:///tmp/test.html'
    su browser -c '/src/target/debug/sillar --headless --screenshot=/tmp/page.png http://127.0.0.1:8000/'

`sillar mcp` keeps a session open over standard input and output, with a tool to run JavaScript in the page
(`docs/HEADLESS.md`). The sandbox needs Landlock, seccomp and unprivileged user
namespaces; without them no page is opened, and on purpose there is no switch to turn it off. In a privileged container it
works if the host kernel allows those namespaces (on Ubuntu, `kernel.apparmor_restrict_unprivileged_userns=0`); Docker's
default profile blocks them. The parsers and engines can always be exercised through the tests and small programs that use
the crates.
Tests run per crate: `cargo test -p sillar-js`. Several crates have a `tests/hostile.rs` with inputs made to break them.

## How we rate severity

- **Critical:** code execution or memory corruption in the browser process caused by web content, an escape from a
  sandboxed process, or installing an update that is not signed by us.
- **High:** memory corruption in a sandboxed process; bypassing the same-origin policy or site isolation; accepting an
  invalid certificate; a compromised renderer reading or writing another site's data, or files, through the browser process.
- **Medium:** bypassing CSP, iframe sandboxing or a permission prompt; spoofing the address bar; leaking data across
  origins; a page that takes down the browser process.
- **Low:** a page that only takes down its own process, by a panic, a stack overflow or using too much memory or CPU,
  beyond the limits written in the code.

## Anything to leave alone

- Rust panics with no effect beyond the page's own process: one report for each root cause is enough.
- Features the browser does not have yet, and differences from other browsers with no effect on security.
