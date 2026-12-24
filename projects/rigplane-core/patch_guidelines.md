# How we would like patches made

## Size and scope of a fix

- As narrow as possible: fix the reported root cause at the faulty call site
  or in the one shared helper that all affected call sites use. No unrelated
  refactoring, renaming or reformatting.
- If the same missing check affects sibling surfaces (web API, rigctld, TCI),
  say so in the report; patch the reported one and list the others rather
  than rewriting all three.
- Do not add runtime dependencies. The core package deliberately depends only
  on a small set (`aiohttp`, `pyserial`, `numpy`, `platformdirs`); a fix that
  needs a new dependency will not be merged as is.

## Code style

- Python >= 3.11, formatted and linted with Ruff (configuration in
  `pyproject.toml`); match the surrounding code.
- Type annotations on public functions; docstrings on public classes and
  methods (Google/NumPy style), as `CONTRIBUTING.md` requires.
- Few comments: only where the reason for the code is not obvious.
- No debug output or logging of credentials, tokens or raw client input left
  in the patch.

## Tests

- Add a regression test that fails without the fix, in the nearest existing
  file under `tests/` (protocol tests live next to the suites listed in
  `CONTRIBUTING.md`; web tests under `tests/web/`). Use the fake-radio
  fixtures rather than requiring hardware.
- Run the affected test file plus `tests/smoke` before proposing the patch.

## Branch and commit message

- Against `main`. Conventional Commits with the issue number in scope when
  there is one, for example `fix(#123): validate CI-V frame length before dispatch`.
