## Patch requirements

These guidelines apply to patches proposed for the Tarantool repository. A
patch must be a minimal, self-contained change against the current `master`.
It should fix one problem, include a test, and avoid unrelated changes.

### Code style

* For C code we use Linux Kernel style; the rest is in the [developer
  manual](https://www.tarantool.io/en/doc/2.3/dev_guide/guidelines_index/). To
  verify coding style, the `indent` (`apt install indent`) tool might be used
  [1]. However code style also depends on the file you edit. The file can
  belong to a third party library with its own code style very different from
  Tarantool's. For Lua code look at the style in the existing files. The most
  common code style problems are:
    * Pay attention to multi-line statement alignment, especially when
      editing existing code. See if the changes break the alignment and fix
      it.
    * In C, comments outside and inside functions should start differently.
      `/**` is for documentation comments, `/*` for local, non-documented
      comments. The rule is simple: outside a function use `/**`, inside use
      `/*`.
      ```c
      /**
       * Out of function comment, option 1.
       */

      /** Out of function comment, option 2. */

      int
      function()
      {
          /* Comment inside function, option 1. */

          /*
           * Comment inside function, option 2.
           */
      }
      ```
    * The maximal width of a code or comment line is 80 symbols, including
      tabs, whitespaces and indentation.
    * In C, do not apply `!` to non-boolean values. To check that an integer
      is not 0, use `!= 0`; to check that a pointer is not `NULL`, use
      `!= NULL`. The same applies to `==`.
    * In C use tabs, not whitespaces. Tab width is 8 symbols. In Lua use
      whitespaces; the indentation step is 4 whitespaces.
    * Remove trailing whitespaces and tabs.

* Check comments, commit title and variable names for grammar. Typos are one
  of the most common problems. Enable a spell checker in your editor if it
  has one. Start sentences with a capital letter and end them with a dot,
  everywhere: in code, tests and the commit message.

* If a function declaration and its implementation are separated, put the
  function comment on the declaration, usually in the header file. Do not
  duplicate it.

* If a comment describes function parameters and return values, use Doxygen
  syntax. The most common problems:
    * To mention a function parameter, use `@a <param-name>`, not
      `@<param-name>`.
    * Use `@retval` for individual values and `@return` for the value in
      general:
      ```
      For individual values:
      @retval <value1> Description.
      @retval <value2> Description.

      For value in general:
      @return Description.
      ```

* Keep comments and function signatures synchronized. Double-check that
  parameter names in the comment match the signature and mean the same. When
  you change one, change the other.

### Testing

* Every patch should have a test, except rare cases discussed individually.
  A feature usually has many tests; a bug usually has one or two.
    * The test must fail without the patch.
    * The test should not be slow: usually it runs in less than a second.
      Exceptions are tests that start multiple instances or stress tests.
    * A test for a bugfix should be in a separate file named
      `gh-####-short-description.test.lua`, where `####` is the GitHub issue
      number. When the reproducer is simple, adding new cases to an existing
      test is preferred.
    * A test for a feature may have its own file or be added to an existing
      suitable file. A new file is named `feature-name.test.lua`, without an
      issue number.

* The whole test suite should pass locally and in CI, not counting old bugs
  unrelated to the patch.

* The test should not be flaky. It should pass when run tens of times in
  parallel and in a row. Avoid fixed timeouts like "wait 100 ms hoping that
  something finishes in the background".

* The test and its dependencies must work inside the built image with no
  network access.

### Commit message

* Commit title should have the form `<subsystem>: <description>`. The
  subsystem is almost always needed; see `git log` for examples. The
  description starts with a lowercase letter, has no dot at the end and uses
  the imperative mood. Titles like `Added fix`, `Bug fixed` or
  `Some refactoring` are bad. The commit message should describe why the
  patch is needed and, optionally, what was done.

* The commit title limit is 50 symbols including the subsystem name; the
  commit message should fit 72 symbols per line. The 50-symbol limit is
  optional when it is too small. The 72-symbol limit does not apply when you
  need to paste something long unchanged, such as failed test output.

* If you reference an old commit by hash, add the referenced commit title so
  the reference looks like `abcdehash ("the old commit title")`. Use
  `git log --pretty=format:'%h ("%s")' -1 <hash>` to generate it.

### General coding points to check

* In C, check that `diag_set()` is set in all error places. Usually these are
  OOM errors.
* Use `const` for parameters when possible.
* **Do not make changes unrelated to the patch.** Do not mix style fixes or
  refactoring with a functional change. Unrelated changes make review harder
  and break `git blame`; they will be dropped.
* Commits should be atomic and not splittable into smaller patches. If a
  problem splits into independent tasks, do them in separate commits, not in
  one huge commit.
* Do not modify `third_party/` or generated files unless the patch is
  specifically about them.

### References

[1] Indent command to format code. The result does not necessarily pass
the review.

```
linux $ indent -nbad -bap -nbc -bbo -hnl -br -brs -c33 -cd33 -ncdb -ce \
-ci4 -cli0 -d0 -di1 -nfc1 -i8 -ip0 -l80 -lp -npcs -nprs -sai -saf \
-saw -ncs -nsc -sob -nfca -cp33 -ss -ts8 -il1 <filename>

mac $ indent -nbad -bap -nbc -br -brs -c33 -cd33 -ncdb -ce -ci4 -cli0 \
-d0 -di1 -nfc1 -i8 -ip0 -l80 -lp -npcs -nsc -sob -i8 -sc <filename>
```
