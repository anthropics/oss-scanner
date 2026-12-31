# Threat model

## What this project does and where untrusted input enters

chasquid is an SMTP (email) server written in Go. It receives mail from the
internet, accepts mail from authenticated users (submission), delivers to local
users via an external mail delivery agent, and sends mail to other servers.

Untrusted input comes from:

- SMTP clients: commands, addresses, message contents, authentication attempts,
  TLS handshakes, and connection behaviour.
- Remote SMTP servers we deliver to: their replies and TLS certificates.
- DNS replies (MX, SPF, DKIM, MTA-STS), and MTA-STS policies fetched over HTTPS.

Authenticated users are trusted to send mail, but not to access other users'
mail or credentials, run code, or change the server's configuration.

The administrator is trusted, and so is everything they control: the
configuration, the data directory, certificates, hooks, the mail delivery
agent, Dovecot, HAProxy, and the environment.

## Components that matter most

- `internal/smtpsrv`: the SMTP server, and the main attack surface.
- `internal/auth`, `internal/userdb`, `internal/dovecot`: authentication.
- `internal/courier`, `internal/smtp`, `internal/sts`, `internal/domaininfo`:
  outgoing delivery, and TLS downgrade protection.
- `internal/dkim`: DKIM signing and verification.
- `internal/normalize`, `internal/envelope`, `internal/aliases`,
  `internal/queue`: address handling, alias resolution, and queueing.
- `etc/chasquid/hooks/post-data`: the default hook, a shell script which handles
  data from untrusted messages.

These matter less:

- The monitoring HTTP server: it is optional, and must not be exposed to the
  internet.
- Command-line tools under `cmd/`: they are run by the administrator, or by
  other software on the same machine.

These are out of scope, except as drivers: `test/`, `internal/testlib`, and
`docker/`.

SPF checks are done by `blitiri.com.ar/go/spf`, which is a separate project. If
the problem is in a dependency, please say so, and show how it affects chasquid.

## How to exercise it

The source is in `/src`, and the built binaries are in `/go/bin`.

Run the tests as the `chasquid` user, never as root: some of them misbehave as
root, and can even replace `/dev/null`. From `/src`:

- `su chasquid -c "go test ./..."` runs the unit tests.
- `su chasquid -c "go test -fuzz=FuzzConnection ./internal/smtpsrv"` fuzzes the
  SMTP server. `internal/aliases`, `internal/auth` and `internal/normalize` have
  fuzz tests too.

Failures that only happen when running the tests as root are not
vulnerabilities.

The integration tests in `test/` need extra software which is not in this image.
They are still useful as examples of how to configure and run the server.

## How to rate severity

- Critical: unauthenticated remote code or command execution.
- High: open relay, authentication bypass, reading or modifying other users'
  mail or credentials, sending or accepting credentials without TLS, SMTP
  smuggling, a single unauthenticated client reliably crashing the server (see
  below), or bypassing SPF, DKIM, MTA-STS or the per-domain TLS level tracking
  (see below).
- Medium: header or log injection, and denial of service using resources far out
  of proportion to what the attacker sends.
- Low: minor information leaks.

A bypass of SPF, DKIM, MTA-STS or TLS level tracking is high only if it works in
a realistic scenario, against a correctly configured domain that the attacker
does not control. For example, getting an SPF pass for someone else's domain,
when its valid record does not allow the attacker's address.

If it needs the affected domain to have invalid or unusual records, or only
affects a domain the attacker controls, then it is low at most.

Similarly, a crash (including running out of memory) is high only if it works
against a reasonably configured server, with realistic resources. If it needs an
unrealistic setup, for example a server with only 8 MiB of RAM, then it is low
at most.

## Anything to leave alone

- Denial of service by sheer volume of traffic or connections.
- Accepting unauthenticated mail for local users, or without TLS, from domains
  not seen using TLS before. This is how SMTP works.
- Finding out which addresses exist through `RCPT TO`: we reject unknown local
  users there on purpose.
- Authenticated users sending mail with any `MAIL FROM` address: we trust them.
- Problems that need a malicious administrator, or a malicious configuration.
