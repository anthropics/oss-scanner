# How we would like patches made

## Size and scope of a fix

- Fix the root cause, as narrowly as possible. No refactoring or unrelated
  cleanup.
- If the same mistake occurs in related code, fix it there too. Put shared logic
  in a helper function rather than copying it.
- Keep documented behaviour. If a fix must change it, say so clearly.

## Code style

- C: C11, 2-space indent, at most 80 columns, in the style of the surrounding
  code; `.clang-format` is at the root. Use `bool` for truth values. No
  recursion over terms in C: use the existing term agenda or an explicit stack.
- Report errors as Prolog exceptions using `PL_error()` or the `PL_*_error()`
  functions, not by printing a warning or aborting.
- Prolog: follow the surrounding code. Import predicates rather than using
  `Module:Goal` calls.
- Few comments, only where the code is not obvious.

## Tests

- Add a regression test that fails before the patch and passes after it, to the
  nearest existing PLUnit file in `tests/` or `packages/<package>/`.
- Put the expected result in the head: `test(name, X == 1) :- ...`, or
  `test(name, error(type_error(_,_))) :- ...`.

## Branch and commit message

- Against `master` of the repository that holds the code. Each directory in
  `packages/` is its own git repository: make a separate patch for each
  repository and do not include submodule pointer changes.
- Fix and test go in one commit, as `git format-patch` output.
- Subject: `FIXED: ` followed by what was wrong, at most 72 characters. Use
  `MODIFIED: ` if the change is not backward compatible.
