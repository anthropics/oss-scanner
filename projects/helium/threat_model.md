# Helium threat model

## What Helium is

Helium is a desktop web browser built on Chromium. This repository does not contain a full browser source tree. It
holds the files Helium adds to Chromium (`chromium/`, at the paths they have in the Chromium tree), a quilt patch series
for existing Chromium files (`patches/series`, applied in order), resources, build flags (`flags.gn`) and the Python
tooling that turns a Chromium source tarball into Helium's source.

This covers all platforms: code for Linux, macOS and Windows is here too, mostly in `patches/helium/<platform>/` and
platform-specific files in `chromium/`. The platform repositories (helium-linux, helium-macos, helium-windows) package
the result and patch the Sparkle and WinSparkle sources they download; they are out of scope here.

In the scanner image:

- `/src` is this repository.
- `/chromium/src` is Chromium at the version in `chromium_version.txt` with `/src/chromium` copied in and every patch in
  `patches/series` applied (domain and name substitution are not applied, so URLs and `Chromium` identifiers are left as
  upstream has them). If a file exists under `/src/chromium`, Helium added it. Otherwise, find what Helium changed in it
  with `grep -l <path> /src/patches -r`.
- `/opt/helium/helium` (also `helium` on PATH) is the latest Linux release. It may trail `main` by a Chromium
  milestone, so check that a finding still applies to the patched source. It needs `--no-sandbox` when run as root
  and `--headless` because there is no display.

Nothing in `/chromium/src` is compiled: a Chromium build does not fit in the image's build budget. The macOS and Windows
code cannot be run here, so findings in it have to be established by reading the code. The Sparkle and WinSparkle sources
are not in the image, only Helium's integration with them.

## Scope

Helium follows Chromium's threat model. Read `/chromium/src/docs/security/faq.md` and
`/chromium/src/docs/security/severity-guidelines.md` before reporting; where this file does not say otherwise, they
decide what is a vulnerability and how severe it is.

Look at what Helium changes or adds: the code in `chromium/` and `patches/`, and the source they produce. Helium
removes or replaces several Google services with its own (sync, extension and component downloads, updates, search,
onboarding), so new code that talks to Helium's services, parses their responses, or exposes new browser-process
functionality to web content, WebUI or extensions deserves the closest look. A bug that exists unchanged in upstream
Chromium is out of scope, unless a Helium change makes it reachable or worse.

The updater integration (Sparkle on macOS, WinSparkle and `chrome/installer/helium_update_helper` on Windows) is in
scope. Anything that lets an attacker get an update installed that Helium did not sign, or otherwise affects what the
updater fetches and runs, is critical, as is a way for an unprivileged process to make the Windows installer, update
helper or elevation service act with higher privileges.

The attackers that matter are the ones Chromium considers: a malicious web page, a compromised renderer trying to
reach the browser process, a network attacker, and a malicious extension trying to exceed its permissions. For Helium,
add a malicious or compromised response from a Helium service, including the update feed, or from a sync server.

## Out of scope

As in Chromium:

- Physically-local attacks and compromised machines: anything that needs the attacker to run code as the user,
  write to the profile directory or install directory, set environment variables or command-line flags, or reach an
  open debugging port. Privilege escalation from an unprivileged process to SYSTEM or administrator, as above, stays in
  scope.
- Enterprise administrators and policy, which are privileged.
- Script run by the user themselves: `javascript:` URLs typed into the omnibox, bookmarklets, DevTools.

In this repository, `devutils/`, `utils/`, `i18n/` and `resources/` are build-time tooling and data, and are out of
scope unless a bug lets a third party change what ends up in a build.

## How you would like reports

Name the Helium change that introduces the bug (the file under `chromium/`, or the patch under `patches/`) and the
source file and line. Give a reproducer against the release binary where possible, and say when a finding was only
confirmed by reading code.
