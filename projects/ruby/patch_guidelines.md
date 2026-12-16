# How we would like patches made

## Size and scope of a fix

- As narrow as possible: fix the root cause in the faulty function. No
  refactoring, renaming or unrelated cleanup.
- If the same mistake is in sibling functions, fix them in the same patch and
  say so.
- For code under `lib/` or `ext/` that belongs to a default gem, note the
  upstream repository (`https://github.com/ruby/<gem>`); the fix lands there
  first and is then synced here.

## Code style

- Follow the surrounding code. C code uses 4-space indentation and the
  existing brace style of the file; do not reformat lines you are not changing.
- Few comments: only where the code is not obvious.
- Ruby code uses 2-space indentation.

## Tests

- Add a regression test to the nearest existing file under `test/` (for
  example `test/ruby/test_string.rb` for `string.c`), using
  `assert_separately` or `assert_in_out_err` when the bug crashes the process.
- The test must fail before the patch and pass after it.

## Branch and commit message

- Against `master`.
- Subject line says what changed, in the imperative, under about 70
  characters; mention the method or file. Body explains why in a few lines.
