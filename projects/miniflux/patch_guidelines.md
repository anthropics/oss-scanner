# How we would like patches made

- Fix the root cause, and the same mistake in sibling code. Do not refactor, rename or reformat anything else.
- Reuse existing helpers. No new dependency, and no new configuration option unless there is no other way.
- Do not break the public APIs.
- Follow the surrounding code. Run `gofmt` and `go vet ./...`. Comments only explain why.
- New Go files start with the SPDX license header used in the other files.
- Add a regression test that fails without the fix, with the standard `testing` package, in the existing test file. Unit tests must not need a database or the network.
- One commit against `main`, with a Conventional Commits message such as `fix(sanitizer): reject non-web schemes in iframe URLs`. The body says what was wrong and who was affected.
- No co-author and no mention of AI tools.
