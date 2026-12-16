# How we would like patches made

Patches are reviewed by the Envoy security team and usually land through a private fork, then in security releases
of every supported branch. Small, obviously correct patches backport cleanly.

## Size and scope of a fix
- Fix the root cause, where the invalid state is created, rather than where it is noticed. If sibling call sites
  share the same mistake, fix them in the same patch.
- Keep it narrow: no refactoring, no renaming, no reformatting of untouched code, and no changes to the public API
  protos under `api/` unless the fix cannot be made without one.
- Handle untrusted input gracefully: reject it with a protocol error, a stream or connection reset, or a local reply,
  and count it in an existing stat where there is one. Do not use `ASSERT` for untrusted input (it is compiled out of
  release builds), and do not add `RELEASE_ASSERT`, `PANIC` or exceptions on the data plane (see `STYLE.md`).
- If the fix changes behavior that legitimate traffic or configurations might rely on, put it behind a runtime guard:
  add `RUNTIME_GUARD(envoy_reloadable_features_<name>)` to `source/common/runtime/runtime_features.cc` and keep the old
  behavior when `Runtime::runtimeFeatureEnabled("envoy.reloadable_features.<name>")` is false.

## Code style
- Follow `STYLE.md`. Format C++ with the `.clang-format` at the root of the repository (100 columns).
- Few comments: only where the code is not obvious. Do not mention CVEs, advisories or exploitation in code,
  comments or test names.

## Tests
- Add a regression test that fails without the fix, next to the existing tests of the code you change: unit tests in
  `test/` mirror `source/`, and protocol-level bugs belong in an integration test in `test/integration/` (for example
  `protocol_integration_test.cc` or `multiplexed_integration_test.cc`). Follow the fixtures and mocks of the nearby
  tests.
- If a fuzzer found the bug, also add the minimized input to that fuzzer's corpus directory.
- Envoy cannot be built in the scanning environment, so say plainly that the patch has not been compiled or run.

## Branch and commit message
- Against `main`. Subject line in the form "component: what changed", for example "http2: reset stream when header
  block exceeds limit".
- Do not add release notes under `changelogs/`; the security team writes them when the issue is disclosed.
