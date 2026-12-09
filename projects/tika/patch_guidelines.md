# How we would like patches made

## Size and scope of a fix
- Fix the root cause at the shared chokepoint when there is one, not only the reported call site: XML goes through
  `XMLReaderUtils`, external processes through `ProcessUtils` and the external-process helpers, config through
  `tika-serialization`. If sibling parsers have the same defect, fix them in the same patch.
- No unrelated refactoring, renaming or reformatting.
- No new dependencies unless unavoidable, and then only with an ASF-compatible license.
- Do not paper over a parser bug in `AutoDetectParser` or `XHTMLContentHandler`; fix the parser.
- Treat every length, count or size read from a document or request as untrusted: never allocate, skip or loop by it.

## Code style
- Java 17. Match the surrounding code; spotless and checkstyle run in the build.
- ASF license header on every new file.
- Few comments: one short line, only where the reason is not obvious from the code. No comment that restates the
  code or describes the change.
- No author tags and no AI attribution in source files.

## Tests
- Every fix comes with a JUnit 5 regression test, in the module that contains the fix, that fails without the fix.
- Build test inputs in code or add a small synthesized fixture under `src/test/resources/test-documents`. Do not add
  real-world documents.
- An XML-bearing format gets a case in `TestXXEInXML`.
- Run it with `./mvnw clean test -pl <module> -Dtest=<TestClass>`.

## Branch and commit message
- Against the `main` branch.
- Subject line in the form `TIKA-XXXX: what changed`, leaving `TIKA-XXXX` literal for the maintainers to fill in.
