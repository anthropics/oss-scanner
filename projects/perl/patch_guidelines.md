# How we would like patches made

## Size and scope of a fix

- As narrow as possible: fix the root cause in the faulty function. No
  refactoring, renaming or unrelated cleanup.
- If the same mistake is in sibling functions, fix them in the same patch and
  say so.
- Patch code under `cpan/` and `dist/` here like any other code, and name
  the distribution so the team can pass the fix upstream.
- Code and tests only. Do not write or change documentation (`pod/`, POD in
  modules, `perldelta`, `Changes`); the project's `AI_POLICY.md` does not
  accept generated documentation, and we write it ourselves.
- Do not patch generated files (`regnodes.h`, `opcode.h`, `embed.h`,
  `proto.h` and others written by `regen/`); change the source under `regen/`
  or `embed.fnc` and say that `make regen` must be run.

## Code style

- Follow `pod/perlhacktips.pod` and the surrounding code: only the C99
  features perlhacktips allows, 4-space indentation, the existing brace
  style. Do not reformat lines you are not changing.
- Use the existing API macros (`SvPV_const`, `STRLEN`, `Newx`, `croak`, ...)
  rather than raw libc calls.
- Few comments: only where the code is not obvious, and never more than a
  line or two.
- Do not bump any `$VERSION` or other version number; we do that ourselves.

## Tests

- Add a regression test to the nearest existing test file (for example
  `t/op/pack.t` for `pp_pack.c`, `t/re/pat.t` for the regex engine, or the
  module's own `t/` directory), using `fresh_perl_is` or `fresh_perl_like`
  when the bug crashes the process.
- The test must fail before the patch and pass after it.

## Branch and commit message

- Against `blead`, as `git format-patch` output. We backport to the maint
  branches ourselves.
- Subject line says what changed, in the imperative, under about 70
  characters; mention the function or file. Body explains why in a few lines.
