# Threat model

## What Ladybird is, and where untrusted input enters

Ladybird is a web browser, with its own engine. The untrusted input is web content: everything a page or a server can
send, such as HTML, CSS, JavaScript, WebAssembly, images, fonts, audio, video, and the network responses themselves
(HTTP, WebSocket, DNS). Ladybird assumes all of it is hostile.

Ladybird is split into processes, and most of them are sandboxed on Linux (see Services/*/SandboxLinux.cpp and
Libraries/LibSandbox):

- **WebContent** (Services/WebContent, with Libraries/LibWeb, LibJS, LibWasm, LibGC, LibRegex): parses, runs, lays out
  and paints a page. One per page; sandboxed.
- **RequestServer** (Libraries/LibHTTP, LibDNS, LibWebSocket): all network access. Sandboxed.
- **ImageDecoder** (Libraries/LibImageDecoders, LibGfx): decodes images. Sandboxed.
- **Compositor**, **MediaServer**, **VideoDecoderServer**, **AudioServer**, **CameraServer**, **WebRTCClient**:
  sandboxed.
- **The browser process** (UI/Qt, Libraries/LibWebView) and **Hub** (Services/Hub): not sandboxed. They talk to every
  other process over IPC (Libraries/LibIPC; the message definitions are the *.ipc files).

## Components that matter most / least

- Most: LibJS (including its bytecode interpreter and JIT), LibWasm, LibWeb, LibGC, LibRegex, the image decoders, and
  the IPC endpoints of the unsandboxed processes.
- In scope, but less important: Libraries/LibDevTools and Services/WebDriver, which are only reachable when the user
  starts Ladybird with a DevTools or WebDriver port.
- Out of scope: third-party libraries, such as those vcpkg builds (Skia, ICU, FFmpeg, curl, OpenSSL, and others).
  A bug in how Ladybird uses one of them is in scope.
- Out of scope: Tests/, Meta/, Utilities/ and Documentation/.

## How to exercise it

The image doesn’t build Ladybird. It installs the latest Linux release, which may trail the source in /src by a week.
That release runs without a display, and prints the text of the page it loads:

    ladybird --headless=text --temporary-profile file:///tmp/test.html

--headless=layout-tree prints the layout tree instead, and --headless=screenshot saves a screenshot. The source’s own
regression tests are in Tests/LibWeb and Tests/LibJS, and show how each feature is meant to behave.

## How you rate severity

Ladybird’s SECURITY.md (in /src) says what’s in scope. Within that scope:

- **Critical:** Code execution or memory corruption in an unsandboxed process, triggered by web content, or an escape
  from a sandboxed process.
- **High:** Memory corruption in a sandboxed process, triggered by web content (a use-after-free, an out-of-bounds read
  or write, or type confusion); or a bypass of the same-origin policy or of site isolation.
- **Medium:** A bypass of Content Security Policy or of iframe sandboxing; spoofing of the address bar or of other
  browser UI; or a leak of cross-origin data.
- **Low:** A flaw that needs an already-compromised WebContent process first, such as an IPC message the browser process
  doesn’t validate. SECURITY.md lowers these, since the browser process doesn’t yet treat every request from
  WebContent as untrusted.
