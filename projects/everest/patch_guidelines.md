# How we would like patches made

## Size and scope of a fix

- As narrow as possible: fix the root cause where the untrusted input is first handled, no refactoring and
  no unrelated cleanup. If the same flaw exists at other call sites, list them in the report and fix them in
  the same patch only when the change stays small.
- Do not change `interfaces/*.yaml`, `types/*.yaml`, module manifests or config keys unless the fix cannot be
  made without it; these are public API. Say so in the report when it is needed.
- Do not edit generated code: nothing under `build/`, and in files with `// ev@<uuid>:v1` markers only
  the regions between paired markers.

## Code style

- C++17, formatted with the `.clang-format` at the repository root (LLVM base, 4 spaces, 120 columns).
- PascalCase for classes and structs, `snake_case` for functions and files, `m_` prefix for members.
- Return values and `std::optional` over exceptions for expected conditions. Log with `EVLOG_*`, never
  `std::cout` or `printf`.
- Few comments: only a constraint, a spec reference or a non-obvious reason. Comments describe the code as it
  is and do not mention the finding, the report or the previous behavior.

## Tests

- Add a regression test next to the existing tests of the component (`tests/` or `test/` inside the library
  or module directory), registered with CTest. It must not rely on a fixed port or a shared path, because CI
  runs the tests in parallel.

## Branch and commit message

- Against `main`. Subject in Conventional Commits form naming the module, for example
  `fix(EvseSecurity): reject certificate chains without a leaf`.
- The commit needs a `Signed-off-by` line from the human who submits it (DCO); do not add one yourself.
