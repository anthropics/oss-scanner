<!-- Threat model for the OSS Scanner enrolment of shelly. -->

# Threat model

## What this project does and where untrusted input enters

Shelly is a Secure Shell (SSH) client for Android: a tabbed terminal, an SFTP file browser, saved commands, and
on-device key management. It connects out to servers the user configures. It is not a server and opens no listening
socket.

Untrusted input enters at four places, in rough order of how much I care about them:

1. **The SSH/SFTP transport itself.** Everything a remote server sends — version banner, KEXINIT algorithm lists,
   host key and its signature, `SSH_MSG_KEX_*` payloads, channel data, SFTP packets, packet lengths and padding — is
   attacker-controlled if the user connects to a hostile or compromised host, or if the connection is intercepted.
   This code path is JSch 2.28.8 plus BouncyCastle bcprov-jdk18on 1.87. Bugs here are the ones that matter: a
   pre-auth parsing flaw in a client is remotely triggerable by anyone who can answer on port 22.
2. **The interactive terminal stream.** The terminal renders output from the remote shell through an xterm.js
   WebView surface. Escape sequences, clipboard escape sequences (OSC 52), hyperlinks and title-setting sequences are
   all remote-controlled and reach a WebView, which is a much richer attack surface than a plain text view.
3. **The SFTP file browser and editor.** Filenames, file contents, and preview payloads come from the remote host.
   The preview renders text, code, logs and images; the editor writes back to the server. A malicious filename or a
   crafted image is remote input reaching Android's rendering and file APIs.
4. **Imported key and host-profile material.** A user can import a private key file, and hosts can be created from a
   pasted `ssh user@host -p port` string. Both are local-but-untrusted: a malicious key file or a crafted connect
   string should not be able to escape its parser.

## Components that matter most / least

**Most important — crypto and key material.** `data/SshConnection.kt` and `data/SshTarget.kt` drive JSch;
`ui/keys/KeysScreen.kt` and the repository behind it generate an Ed25519 keypair on device and import private keys;
the password, private-key, passphrase and snippet store is encrypted under an Android Keystore-backed key. A flaw
that leaks a private key, weakens key generation, downgrades the negotiated algorithm, or mishandles a passphrase is
critical regardless of how hard it is to trigger. Host key verification and the "strict host key checking" setting in
`ui/components/HostTrustDialog.kt` are security-critical by definition: if a changed fingerprint can be accepted
without the user's deliberate action, the client's whole trust model is void.

**Important — the terminal and preview surfaces.** `ui/terminal/*` and `ui/sftp/FilePreview.kt`. These take remote
bytes into a WebView and into Android view rendering. I care about anything that turns remote output into code
execution, navigation, file access, or clipboard exfiltration without user intent.

**Important — session persistence.** `session/SessionService.kt` keeps shells alive in the background behind a
notification and holds live credentials in memory. Lifetime bugs here matter.

**Less important, still in scope.** Compose UI layout and theming, navigation, settings screens, the host list and
command-history screens. A crash from malformed local data is worth reporting but is not a security finding on its
own.

**Out of scope.** Third-party dependencies themselves — JSch, BouncyCastle, AndroidX, the bundled fonts and the 18
colour schemes under `app/src/main/assets/terminal/`. If the vulnerability is in those libraries, report it upstream;
tell me only if Shelly uses the library in a way that makes the bug exploitable when it otherwise would not be. Also
out of scope: anything that requires a rooted device, a malicious app with the same signing key, physical access to
an unlocked device, or a user who has deliberately disabled a protection.

## How to exercise it

- The project builds with `./gradlew :app:assembleDebug` (JDK 17, Android SDK 35). The Dockerfile in this enrolment
  does exactly that, plus `:app:compileDebugUnitTestSources`, and then warms the unit-test runtime with
  `:app:testDebugUnitTest`. There is currently no unit-test source set in the repository, so expect that warm-up step
  to report "no tests" — that is expected, not a build failure, and it is why the step ends in `|| echo WARNING`.
- Build the debug APK and read the compiled Kotlin, or work directly from source. The crypto-relevant code is
  concentrated in `app/src/main/java/com/shelly/app/data/` (`SshConnection.kt`, `SshTarget.kt`, `Transfers.kt`,
  `LocalShellStore.kt`) and `ui/keys/KeysScreen.kt`.
- For protocol-level work, the most useful harness is a hostile SSH server: one that advertises unexpected
  algorithms, sends oversized or malformed KEX packets, or presents a host key whose signature does not verify. There
  is no such harness in the repo; writing a throwaway one against JSch's `Session` API is the practical route.
- The terminal surface can be exercised without a device by feeding escape sequences into the xterm.js surface in a
  headless WebView, or by reading `TerminalSurface.kt` and the bundled xterm.js asset for how remote output is
  bridged into the WebView.

## How you rate severity

- **Any** path that discloses, weakens, or bypasses protection of a private key, passphrase, password, or the
  Keystore-wrapped store: **critical**. No exploitation precondition lowers this.
- A host key or fingerprint check that can be bypassed, or a changed fingerprint accepted without explicit user
  action: **critical**.
- Remote code execution, or any path from remote SSH/SFTP output to arbitrary code or native memory corruption in the
  client: **critical**.
- Downgrade of a negotiated algorithm to a weaker one, or acceptance of a host key type the user did not trust:
  **high**.
- Remote file read/write outside the directories the user opened, or clipboard/navigation escape out of the terminal
  surface: **high**.
- Denial of service triggerable by a remote server (a crash, hang, or unkillable session): **medium** by default.
  Raise to **high** if it persists across app restarts or cannot be recovered from without clearing app data.
- Anything requiring a rooted device, physical access, or another app with the same signing key: **out of scope**,
  and I would rather you say nothing than report it.

## Anything to leave alone

- Do not report missing certificate pinning: SSH host keys are the trust anchor here, and pinning is what strict host
  key checking already does.
- Do not report that the app stores credentials at all — it does so deliberately, encrypted under Android Keystore.
  Report only a failure of that encryption or of its key handling.
- Do not report debug-build-only settings or `BuildConfig.DEBUG` paths as production vulnerabilities; state them as
  observations at most.
- Do not report the absence of obfuscation, of root detection, or of a jailbreak check.
- Do not report findings in the bundled fonts, colour schemes, or xterm.js asset unless Shelly's own code feeds them
  untrusted data in an unsafe way.
