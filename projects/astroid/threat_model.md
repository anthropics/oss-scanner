# Threat model

## What astroid does and where untrusted input enters

astroid builds a syntax tree from Python source and infers the values and types in it. pylint is its main user.

The main boundary: **parsing and inferring a piece of source must not execute it, or any other code from the analysed
tree.** The analysed source is untrusted: contents, encoding declarations, and the modules it imports.

astroid does import real modules in some cases, to build a tree by introspection:

- C extensions from the standard library, when the name resolves to a standard library path;
- C extensions that the caller allowed with `extension_package_whitelist` or `always_load_extensions`;
- `gi.repository` modules, in `astroid/brain/brain_gi.py`.

The caller's settings, transforms and plugins are trusted.

## Components that matter most / least

Most:

- the decision to import a module: `_can_load_extension` and `_ast_from_c_module` in `astroid/manager.py`, and
  `load_module_from_name` in `astroid/modutils.py`;
- module resolution: `astroid/interpreter/_import/spec.py` and `astroid/modutils.py`. Look for a module in the analysed
  tree that shadows a trusted one, namespace packages, and zip imports;
- brain modules (`astroid/brain/`) that import, or build source code from, something the analysed code controls.

Least: `tests/`, `doc/` and `script/`, which are development tooling. `tests/testdata/` holds deliberately odd packages:
that is test data, not a finding.

## How to exercise it

The checkout is in `/src`, installed in editable mode in `/opt/venv`. Run `python -m pytest tests`.
`astroid.parse(code)` and `astroid.extract_node(code)` build a tree from a string; call `.inferred()` on a node to run
inference. For module resolution, write a small package to disk and use
`astroid.MANAGER.ast_from_file(path)`.

## How we rate severity

- High or critical: running code from the analysed tree with default settings.
- Medium: the same with a non-default but plausible setup.
- Low: limited impact that needs an unusual environment.
- Low, and never higher: crashes, `RecursionError`, slow inference, or high memory use on crafted code. We do not consider
  these vulnerabilities, but we care about robustness and performance, so please report them, with a reproducer.

## Anything to leave alone

- Importing a C extension that the caller explicitly allowed.
- Attacks that require control of the installed packages, the environment variables, or the calling program.
- Wrong inference results.
