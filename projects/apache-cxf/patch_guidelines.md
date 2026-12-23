# How we would like patches made

## Size and scope of a fix
- As narrow as the bug allows: change the faulty method or class, not the
  surrounding code, and do not refactor or re-format unrelated lines.
- Fix the vulnerability itself, at the point where untrusted input crosses the
  boundary. When several modules share one faulty helper, fix the helper rather
  than each call site, and say so in the report.
- Preserve backward compatibility. If closing the hole changes a default or a
  documented behaviour, flag it: it may need a migration note, and sometimes a
  configuration property to keep the old behaviour.
- Security fixes are backported to the supported 4.1.x and 3.6.x lines, so keep
  the change easy to backport: avoid new JDK APIs and wide-ranging changes where
  a narrow fix will do.

## Code style
- Match the surrounding CXF code. The build enforces CXF's Checkstyle and PMD
  rules; a patch must pass them (do not add suppressions to get past them).
  Do not reformat code you did not change.
- Few comments: only where the reason for the change is not obvious from the
  code. A short note on why the input is untrusted is welcome at the fix site.
- Do not add a new dependency to fix a bug. Prefer the JDK and the APIs the
  module already uses.

## Tests
- Add a regression test to the nearest existing test class under the module's
  `src/test`, or a new class beside it. The test should fail before the fix and
  pass after, and should run as a plain unit test without a network where
  possible. Use a test under `systests/` only when the bug cannot be shown
  without a running endpoint.
- Cover the boundary case the fix closes (the external-entity document, the
  wrapped signature, the unchecked header) and a benign case that must keep
  working.

## Branch and commit message
- Against the `main` branch.
- Subject line in the form `CXF-XXXX: what changed` once a JIRA issue has been
  created, otherwise a short imperative summary, for example
  `Reject external entities in the JAX-RS JAXB provider by default`.
- Keep the body short: what was wrong, what the fix does, and any behaviour
  change a user would notice.
