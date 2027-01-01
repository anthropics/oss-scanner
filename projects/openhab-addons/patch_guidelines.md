# How we would like patches made

## Size and scope of a fix
- Keep it narrow: fix the faulty code path in the affected add-on. No refactoring, renames or dependency updates.
- If the same root cause exists in several add-ons, provide one commit per add-on, because they are reviewed by different maintainers.
- Follow `AGENTS.md` and `CONTRIBUTING.md` in the repository root.

## Code style
- Java 21, matching the surrounding code. Keep the null annotations, and do not suppress null warnings.
- Prefer existing openHAB Core and JDK functionality over new helpers or dependencies.
- Format with Spotless: `./mvnw spotless:apply -pl :<bundle name>`.
- Comment only where the reason for the code is not obvious.
- If the fix changes behavior or a configuration option that users see, update the README.md of the add-on.

## Tests
- Add a JUnit 5 regression test under `src/test/java` of the same bundle, with Mockito for handlers and services. Tests must not depend on network access or fixed delays.

## Branch and commit message
- Against `main`. Commit summary in the form "[addon] Capitalized imperative summary", for example "[sonos] Disable external entities in XML parser".
- Do not add a `Signed-off-by` line. The contributor who submits the patch signs it off.
