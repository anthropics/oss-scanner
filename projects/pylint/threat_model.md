# Threat model

## What pylint does and where untrusted input enters

pylint is a static analyser for Python. It parses the code it is given, infers types with astroid, and prints messages.
It is run by hand, from editors and pre-commit, and in CI, including on pull requests from people the project does not
trust.

The main boundary: **with a trusted configuration, linting a file must not execute that file, or any other code from the
linted tree.** The linted source is untrusted: contents, file names, encoding declarations, `# pylint:` pragmas, and the
modules it imports.

The configuration is trusted, because it can run code by design:

- `init-hook` is passed to `exec`, `evaluation` to `eval`;
- `load-plugins` and a custom `output-format` class import the named module;
- `extension-pkg-allow-list` and `unsafe-load-any-extension` import C extensions.

pylint also discovers its configuration from the working directory (`pylintrc`, `pyproject.toml`, `setup.cfg`,
`tox.ini`...) and from parent directories. Running pylint inside an untrusted checkout without
`--rcfile` therefore trusts that checkout's configuration. This is known and by design.

## Components that matter most / least

Most:

- code from the linted tree being imported or executed under a trusted configuration, for example through `sys.path`
  changes (`pylint/__init__.py`, `pylint/lint/utils.py`, `pylint/lint/expand_modules.py`) or module name shadowing;
- a pragma in a linted file reaching an option that runs code or writes files;
- files pylint reads and writes in `PYLINT_HOME`: stats cache (`pylint/lint/caching.py`) and crash reports
  (`pylint/lint/utils.py`);
- `pyreverse` and import graphs: file names, and the arguments passed to graphviz;
- reporters: output that a consumer parses or renders.

Least: `tests/`, `doc/`, `script/`, `examples/` and `pylint/testutils/`, which are development tooling. Parts of
`tests/` and `doc/data/` are deliberately bad code: that is test data, not a finding.

astroid is a separate project with its own enrolment. Report a bug that reproduces with astroid alone there.

## How to exercise it

The checkout is in `/src`, installed in editable mode in `/opt/venv`. Run `python -m pytest tests`.
Functional tests are in `tests/functional/`: a `.py` file with the expected messages in a `.txt` file next to it.

A good reproducer is a small directory to lint and one command, with an explicit `--rcfile` when the finding relies on
the configuration being trusted.

## How we rate severity

- High or critical: running code from the linted tree, or writing to a path the linted code chooses, with a trusted
  configuration and default options.
- Medium: the same with a non-default but plausible setup. For reference, code execution through a pickled cache in a
  shared `PYLINT_HOME` was rated medium (GHSA-22qq-2fwx-7p67).
- Low: limited impact that needs an unusual environment. For reference, overwriting files through symlinks planted in a
  shared `PYLINT_HOME` was rated low (GHSA-r376-8frj-gq9x).
- Low, and never higher: crashes, `RecursionError`, slow inference, or high memory use on crafted code. We do not consider
  these vulnerabilities, but we care about robustness and performance, so please report them, with a reproducer.

## Anything to leave alone

- Code execution that requires control of the configuration, the command line, the environment variables, a plugin, or
  the installed packages.
- False positives and false negatives of pylint's own checks, including security-related ones such as `eval-used`.
