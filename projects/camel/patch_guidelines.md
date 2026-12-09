# How we would like patches made

## Size and scope of a fix
- As narrow as the bug allows: change the faulty method or class, not the
  surrounding code, and do not refactor or re-format unrelated lines.
- Fix the vulnerability itself, at the point where untrusted input crosses the
  boundary. When several components share one faulty helper, fix the helper
  rather than each call site, and say so in the report.
- Preserve backward compatibility. If closing the hole changes a default or a
  documented behaviour, flag it: it needs an upgrade-guide entry, and sometimes
  an explicit opt-in to keep the old behaviour.

## Code style
- Match the surrounding Camel code and the project's formatter and import-order
  configuration at the repository root (the formatter-maven-plugin and
  impsort-maven-plugin setup). Do not reformat code you did not change.
- Few comments: only where the reason for the change is not obvious from the
  code. A short note on why the input is untrusted is welcome at the fix site.
- Do not add a new dependency to fix a bug. Prefer the JDK and the APIs the
  module already uses.

## Tests
- Add a regression test to the nearest existing test class under the module's
  `src/test`, or a new class beside it. The test should fail before the fix and
  pass after, and should run as a plain unit test without a network, a broker or
  a container where possible.
- Cover the boundary case the fix closes (the traversal name, the unfiltered
  header, the external-entity document) and a benign case that must keep working.

## Branch and commit message
- Against the `main` branch.
- Subject line in the form `component: what changed`, for example
  `camel-ftp: reject server-supplied file names that escape the download
  directory`. Reference the `CAMEL-XXXXX` issue in the subject when one has been
  created.
- Keep the body short: what was wrong, what the fix does, and any behaviour
  change a user would notice.
