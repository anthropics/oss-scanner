# How we would like patches made

## Size and scope of a fix
- As narrow as possible: change only the faulty code path and the minimum surrounding code. Do not
  refactor, reformat, or reorder unrelated code in the same patch.
- If the same defect is repeated in a small, obvious set of call sites, fix them together; otherwise
  leave the generalisation to a follow-up.

## Code style
- Follow the repository's `CODING.md`. Reference classes by simple name with an `import`, never by a
  fully qualified name inline.
- Keep comments minimal: explain the fix where it is not obvious, and do not restate what the code
  does.
- Format with the project's Spotless/Checkstyle configuration (`./gradlew spotlessApply`); every new
  file needs the ASF license header.

## Tests
- Add a regression test to the nearest existing test class, using the project's TestNG conventions.
- The test must fail without the fix and pass with it. Prefer a focused unit or in-JVM broker test over
  a container-based integration test.

## Branch and commit message
- Make the patch against the `master` branch.
- Use a semantic subject line in the project's `[type][scope]` form, for example
  `[fix][broker] Reject an oversized frame before allocating for it`.
- Keep the subject and body neutral: describe the behaviour change, and do not call it a security
  fix, a vulnerability or a CVE until the issue has been publicly announced.

## Delivery
- Send the patch privately, as part of the report to `private@pulsar.apache.org`. Never open a public
  pull request or push the fix to a public branch or fork, since that discloses the issue.
