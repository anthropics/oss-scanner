# How we would like reports written

## Layout and length

- About one page. Use these sections, in this order: Summary, Affected code,
  Attacker and preconditions, Reproduction, Impact, Suggested fix.
- One root cause per report. If several endpoints or call sites share the root
  cause, put them in one report and list them together.
- Make the report self-contained. It is read from an encrypted mailbox, so do
  not rely on links to anything outside the report and the repository.

## What every report should state

- The commit that was scanned.
- The file and line, and how a request reaches it: the route and controller
  action, the API endpoint, or the job or task.
- The attacker's starting position, in the terms of the threat model: anonymous,
  a registered user, a gem owner or maintainer (say which role), an organization
  member (say which role), the holder of an API key (list its scopes and whether
  it is limited to one gem), a CI job with an OIDC token, the sender of an
  inbound webhook, or an admin (say whether they are on the rubygems-org team).
- Whether multi-factor authentication on the victim or attacker account changes
  the result.
- Whether production is affected. Name anything the finding depends on that
  differs outside production: a development or test setting, a feature flag, an
  environment variable, or the open-source Avo used in the scan image.
- A reproducer. A Minitest test that fails on the scanned commit is best: give
  the file it belongs in and the command that runs it. Otherwise give the exact
  requests (curl, or `gem` commands) against the development server and the
  seeded account or API key they use.
- What you expected to happen and what happened instead. For an authorization
  bug, show the state that changed: the record, the email, or the job that
  should not exist.
- For a denial of service: the size of the input, the time or memory it cost,
  and how the cost grows with the input.
- For a bug inside a dependency: the gem and its version from `Gemfile.lock`,
  and the rubygems.org code path that reaches it.
- What you did not verify.

## Style

- Plain text or simple Markdown. No tables.
- Start the title with the area, for example `Gem push: ...`, `API keys: ...`,
  `OIDC: ...`, `Organizations: ...`, `Admin: ...`, `Webhooks: ...`.
- State the severity as low, medium, high or critical, with one sentence that
  ties it to the threat model's scale. Add a CWE identifier when one clearly
  fits. A CVSS score is not needed.
- Be factual. Describe what the reproducer shows and do not speculate beyond it.
