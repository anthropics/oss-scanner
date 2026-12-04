# How we would like patches made

## Size and scope of a fix
- The smallest change that closes the hole: fix the faulty code, do not refactor around it.
- Do not add public methods or change public signatures; if the fix seems to need one, say so in the report instead.

## Code style
- `declare(strict_types=1)`, PSR-12, full type declarations on parameters, returns and properties.
- Use protected visibility for non-public properties and methods, never private.
- Clear names instead of comments; add a comment only to explain a non-obvious reason.
- The code must pass PHPStan level 5 (`composer analyse`).

## Tests
- Add a regression test in the `tests/` file that mirrors the changed `src/` file, with a snake_case method name.
  Put reusable fakes in a `Stub` namespace inside that module's tests.
