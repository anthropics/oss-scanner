# How we would like reports written

## Layout and length
- One page or less. Use these sections, in this order: Summary, Attacker, Affected code, Reproduction, Impact, Suggested fix.
- Title: start with the component's directory, then what an attacker can do. For example:
  "worker: a signed-in user can open another user's desktop by replaying a preview token".

## What every report should state
- **Summary:** two or three sentences on who the attacker is and what they gain.
- **Attacker:** the starting position, as one of these:
  - an unauthenticated client on the Internet;
  - a signed-in user with their own computer;
  - code running inside the attacker's own container;
  - a malicious repository, file or web page that a victim opens inside their computer.
- **Affected code:** the file paths and function names, and the entry point that reaches them, such as an HTTP route,
  a tRPC procedure, a Worker route or a sidecar verb.
- **Where it runs:** which computer provider the issue affects: the Cloudflare container, the AWS computer
  (`infra/host-agent/`), local mode (`local/`), or all of them.
- **Scanned commit:** the commit SHA that was scanned.
- **Reproduction:** a unit test or local-process steps that fail before the fix. Do not call any hosted EZiL,
  Cloudflare, Vercel, Supabase or AWS service.
- **Impact:** a rating on the severity scale in `threat_model.md`, with one sentence explaining the rating.

## Style
- Plain English and short sentences. Name things exactly as the code names them.
- One root cause per report. If several call sites share one faulty helper, report the helper once and list the call
  sites.
- Do not paste secrets, tokens or keys. Test fixtures in the repository are fake, and need no redaction.
