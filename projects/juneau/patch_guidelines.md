# How we would like patches made

## Size and scope of a fix
- As narrow as possible: change the faulty method, not its callers, and do not refactor.
- Keep public API signatures unchanged unless the fix cannot work otherwise.

## Code style
- Java 17, tabs for indentation, braces on the same line.
- Few comments: only where the code is not obvious. Javadoc on any new public member.
- Use imports, never fully qualified class names in code.
- Prefer the helpers in `juneau-commons` (`StringUtils`, `CollectionUtils`, `Utils`) over hand-written null or empty checks.

## Tests
- Add a regression test next to the existing tests for that class under `src/test/java`, JUnit 5.
- Name the test for the behavior it checks. Test names and comments describe the behavior neutrally.

## Branch and commit message
- Against the default branch. One sentence subject line, naming the module and the change.
