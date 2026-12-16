# Threat model

This follows the scope of Ruby's vulnerability disclosure program
(https://hackerone.com/ruby) and the security guide in the repository at
`doc/security/security.rdoc`. Read that guide before reporting anything: it
lists APIs that are documented as unsafe for untrusted input.

## What this project does and where untrusted input enters

This repository is CRuby: the interpreter, the core classes, the standard
library, and the default gems.

Ruby source code is trusted. Whoever runs the interpreter chooses the program,
its command line, its environment, and the files on the host. Untrusted input
is data that a correct program, using an API as documented, hands to Ruby to
process: strings and byte sequences in any encoding, numbers, text matched by a
regular expression, data parsed by a standard library or default gem (JSON,
safe YAML loading, URI, CGI escaping, Time and Date parsing, Zlib, StringIO,
strscan, OpenSSL, Socket and the net-* default gems, and so on), file names
and paths taken from data, and bytes read from the network.

## Components that matter most / least

In scope:

- The interpreter and core classes: `*.c`, `*.rb` and headers at the top level,
  `include/`, `internal/`, `enc/`, the regular expression engine (`reg*.c`),
  the parser (`parse.y`, `prism/`), the GC (`gc.c`, `gc/`), and YJIT (`yjit/`).
- The standard library and default gems: `lib/` and `ext/`. Default gems are
  shipped as part of Ruby and are in scope even though each has its own
  upstream repository.

Out of scope:

- Bundled gems, listed in `gems/bundled_gems` and unpacked under `.bundle/` and
  `gems/`. They are reported to their own repositories, not here.
- Experimental features: anything that warns under `Warning[:experimental]`,
  including `Ractor`, `Ruby::Box`, `IO::Buffer` and `Fiber#storage=`. ZJIT
  (`zjit/`) is experimental too. Bugs there are ordinary bugs.
- RDoc run over untrusted Ruby source. RDoc documents trusted code.
- Websites (`*.ruby-lang.org`) and third-party applications.
- Tests, specs, benchmarks, samples and build tooling: `test/`, `spec/`,
  `bootstraptest/`, `benchmark/`, `sample/`, `tool/`, `misc/`, `.github/`.

## Not vulnerabilities

- Anything that needs the attacker to supply or change the Ruby code that
  runs: a script that crashes the interpreter, a hostile C extension, misuse of
  the C API outside its contract, `Fiddle`, `ObjectSpace`, `RubyVM` internals,
  `-r` and `RUBYOPT`. A crash from pure Ruby code is a bug worth fixing, but it
  is not a security issue.
- Behaviour the documentation already warns about: `Marshal.load`,
  `YAML.unsafe_load` and other unsafe deserialisation of untrusted data,
  `eval`, `send` and `public_send` with untrusted names, `Kernel#open` and the
  other command-running methods listed in `doc/security/command_injection.rdoc`,
  `ERB` templates from untrusted sources, and untrusted regular expression
  patterns taking a long time to match.
- Control of launch conditions: command line arguments, environment variables,
  the current directory, load paths, and files on the host.
- Unhandled exceptions such as `SystemStackError`, `NoMemoryError` or
  `ArgumentError` raised on bad input.
- Slow handling of large input. See availability, below.
- Bugs in system libraries (OpenSSL, zlib, libyaml, libffi, GMP), unless Ruby
  uses them wrongly.
- Unsupported Ruby versions and unsupported platforms.

## How you rate severity

Do not overstate severity. Rate what the reproducer shows, not what might be
possible.

- Critical: memory corruption or code execution reachable from untrusted data
  through a documented, commonly used API, with a reproducer showing attacker
  control beyond a crash.
- High: memory-safety bugs (out-of-bounds read or write, use-after-free, double
  free, type confusion) reachable from untrusted data but shown only as a crash
  or sanitizer report; injection or validation bypass in a default gem that
  breaks a security property the gem documents (for example header or request
  smuggling, TLS verification bypass, path traversal out of a stated root).
- Medium: denial of service where small input (a few KB) causes clearly
  disproportionate CPU or memory use; out-of-bounds reads that disclose a small
  amount of memory; issues that need an unusual but documented configuration.
- Low: hardening gaps and issues that need unlikely preconditions.

For availability findings, give the input size, the wall time and the growth
order. Input of tens of KB or more that costs a few seconds is a performance
issue, not a vulnerability. `Regexp.timeout` and the memoised matcher already
bound most regular expression backtracking; say whether they apply.

## How to exercise it

The checkout is at `/src`. There are two builds, each made outside the source
tree and installed:

- `/opt/ruby/bin/ruby`: the default build, from `/build/default`.
- `/opt/ruby-asan/bin/ruby`: an AddressSanitizer build made with clang, from
  `/build/asan`. Use it to confirm memory-safety findings.

Confirm every finding on the default build as well, with YJIT off and, where
it matters, with `--yjit`.

After a patch, rebuild with `make -C /build/default -j"$(nproc)" install` (and
the same for `/build/asan`).

Tests, run from a build directory:

- `make test-all TESTS='ruby/test_string.rb'` runs one file under `/src/test`;
  add `TESTOPTS='-n /pattern/'` to pick tests by name.
- `make test-spec SPECOPTS='/src/spec/ruby/core/string/'` runs ruby/spec.
- `make btest` runs `/src/bootstraptest`.

`/opt/security-policy.md` is a copy of https://www.ruby-lang.org/en/security/.
There is no network during the scan, so tests that need it will fail.

## Anything to leave alone

- Do not report the known issues listed in `/opt/security-policy.md` or
  anything already fixed on `master`.
- Do not report findings that reproduce only with `-DRUBY_DEBUG`,
  `VM_CHECK_MODE` or other debug-only assertions.
