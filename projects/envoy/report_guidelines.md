# How we would like reports written

Reports arrive as GitHub Security Advisories on envoyproxy/envoy, which the Envoy security team triages. Write each
one so that a maintainer who knows Envoy but not this bug can confirm it in a few minutes.

## Layout and length
- One root cause per report. If several call sites share one root cause, list them in one report.
- Title: the component and the effect, for example "http2 codec: use-after-free when a stream is reset during
  header decoding" or "jwt_authn: token accepted after its issuer is removed from the provider list".
- At most one page before the reproducer, with these sections in this order: Summary, Attacker position,
  Configuration, Reproduction, Impact, Root cause, Affected releases, Suggested fix.
- Markdown is fine: GitHub renders it. Put configurations, scripts and logs in fenced code blocks.

## What every report must state
- The attacker position from the threat model: untrusted downstream client, untrusted upstream server, or untrusted
  tenant configuration delivered over xDS.
- The component: "core", or the extension name (for example `envoy.filters.http.rbac`) with its `status` and
  `security_posture` from `source/extensions/extensions_metadata.yaml`.
- The configuration needed, as a complete Envoy YAML file that `envoy --mode validate -c` accepts, kept minimal.
  Say which fields differ from the edge best-practices configuration
  (`docs/root/configuration/best_practices/_include/edge.yaml`), and whether the issue reproduces with that
  configuration plus only the feature under test. Name every runtime guard involved and its default.
- A self-contained reproducer that you ran in the scanning image and that a maintainer can run on a Linux machine: the
  configuration plus a short shell or Python script that plays the client (and the upstream, if one is involved). Prefer
  plain sockets, `curl`, or the Python `h2` library over anything heavier. A finding without one, run from an attacker
  position in the threat model, is not filed.
- The binary it was run against: the output of `envoy --version` and the commit in `/opt/envoy/COMMIT`, and the
  commit in `/opt/envoy/fuzz/COMMIT` for a fuzzer input. If HEAD is ahead of those commits, confirm that the code
  involved is the same at HEAD.
- What the release binary did: crash (with the backtrace trimmed to the relevant frames), hang, wrong response,
  leaked data, or nothing visible. For memory corruption, also the AddressSanitizer report from a fuzzer, trimmed.
- For resource exhaustion: which criterion of the threat model it meets, the amplification factor you measured, how
  you measured it (for example `server.memory_allocated` from the admin `/stats`, or CPU time from `/proc`), and why
  no existing timeout or limit covers it.
- A CVSS 3.1 vector and score, following the severity bands in the threat model.
- Affected releases: the commit that introduced the bug (found with `git log -S`, `git log -L` or `git blame`), and
  the release tags that contain it (`git tag --contains <commit> 'v1.*'`). Say "main only, in no release" when no
  tag contains it: Envoy handles such bugs differently. The supported releases are described in `RELEASES.md`.
- A mitigation that operators can apply before a fix, if there is one: a configuration change, a limit, or turning
  off a runtime guard.

## Style
- Plain, factual language. Do not speculate about exploitability beyond what was demonstrated; say "not
  demonstrated" where it applies.
- Use Envoy's names: extension names, proto field names exactly as in `api/`, stats names, and C++ functions as
  `Class::method`.
- Say "release build" and "debug build" precisely: an `ASSERT` or `ENVOY_BUG` failure alone is not a crash of the
  release build.
- Dates in the YYYY-MM-DD format.
