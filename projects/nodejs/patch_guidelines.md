# How we would like patches made

## Size and scope of a fix
- As narrow as possible: fix the root cause, no refactoring and no unrelated
  cleanup. Security patches are backported to every supported release line,
  so avoid APIs that only exist on `main` when an older one does the job.
- No semver-major behavior change unless there is no other fix. If one is
  needed, say so and propose an opt-out (a runtime flag or option).
- Do not patch files under `deps/`: fixes for vendored dependencies go
  upstream. Describe the upstream fix, and add a Node.js-side mitigation only
  if one is practical.

## Code style
- Follow the surrounding code. JavaScript must pass `make lint-js`, C++ must
  pass `make lint-cpp` and follow `doc/contributing/cpp-style-guide.md`.
- In `lib/`, use primordials as the surrounding code does and throw errors
  from `internal/errors`.
- Few comments: only where the code is not obvious. Do not mention the
  vulnerability report in comments.

## Tests
- Add a regression test under `test/parallel/` (or `test/sequential/` if it
  cannot run concurrently), named `test-<subsystem>-<what>.js`, using
  `require('../common')`. C++-only behavior goes in `test/cctest/`.
- The test must fail before the patch and pass after it.

## Branch and commit message
- Against `main`, one commit.
- Subject `subsystem: what changed` in imperative mood, lowercase after the
  colon, at most 72 characters; body wrapped at 72 columns explaining why.
  See `doc/contributing/pull-requests.md`.
