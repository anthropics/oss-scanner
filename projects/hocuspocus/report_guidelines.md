# How we would like reports written

## Layout and length

Keep a report to about one page, with these sections in this order:

1. Summary: two or three sentences on what is wrong and what an attacker gains.
2. Affected packages: the `@hocuspocus/*` package names and the source files and functions involved.
3. Preconditions: the extensions and options that must be enabled, whether they are defaults, and whether the attacker needs to be authenticated.
4. Reproduction: the smallest sequence of messages or calls that shows the problem and how to run it.
5. Impact and severity: the rating from our threat model and one sentence on why.
6. Suggested fix: a short description, with the patch attached where there is one.

## What every report should state

- The package version from `packages/<name>/package.json` and the commit that was scanned.
- The attacker's starting position: for example, an unauthenticated network client, a client authenticated for a different document, a read-only client, another server instance, or a malicious server talking to the provider.
- The server configuration used: hooks, extensions and any non-default options.
- The exact messages sent, in order. For protocol-level issues, give the message type and the decoded fields, not only raw bytes.
- The observed result and the expected result.
- For denial of service: the size of the input, what happens to the process (crash, hang, memory growth), and whether other connections and documents are affected.
- For race conditions: how often the reproducer succeeds.
- Whether the same root cause affects other packages, if that is known.

## Style

- Short, simple English. Most important information first. No filler.
- One root cause per report. If one flaw affects several packages, send one report and list them.
- Start the title with the package's short name, in the form `server: messages queued before authentication are applied after it fails`.
- Give the reproducer as an ava test where possible, so we can put it under `tests/` and run it.
- Do not include general security advice or background on what a vulnerability class is.
