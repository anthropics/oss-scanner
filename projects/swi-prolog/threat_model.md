# Threat model

## What SWI-Prolog does and where untrusted input enters

SWI-Prolog is a Prolog implementation: a virtual machine and runtime in C
(`src/`), libraries in Prolog (`boot/`, `library/`) and packages in C and
Prolog (`packages/*`, git submodules that are part of this project). It is used
for web servers, for processing XML, RDF and JSON, and for services that run
Prolog code sent by users, such as SWISH (https://swish.swi-prolog.org).

Prolog source code, `.qlf` files, saved states, foreign libraries, installed
add-ons ("packs"), the command line, the environment and the local user are
trusted. Anyone who can supply these can run any code, by design.

Untrusted input is:

1. **Data that a correct program reads or receives**: network traffic, file
   content, and text, numbers and terms derived from these.
2. **Goals and programs run in the sandbox.** `library(sandbox)`
   (`safe_goal/1,2`) decides whether code from an untrusted user may run.
   Pengines (`packages/pengines`) use it to run code received over HTTP.
   Here the attacker writes Prolog code, and everything that the sandbox
   accepts is attack surface, including C-defined built-ins.

## Components that matter most

- Sandbox and pengines: `library/sandbox.pl`, `packages/pengines`, and the
  `sandbox:safe_primitive/1`, `safe_meta/2,3` and related declarations in
  `library/` and `packages/`. A goal that is accepted and has an effect outside
  the sandbox (run a command, access files or the network, read or change
  another module or another user's data) is an escape.
- HTTP server and client, including WebSocket, sessions, cookies,
  authentication, multipart and file serving: `packages/http`.
- TLS, certificates, cryptography, SAML, XML signatures: `packages/ssl`.
- Parsers: `packages/sgml` (SGML, XML, HTML, XML Schema types),
  `packages/semweb` (Turtle, N-Triples, `.trp` database files), `packages/RDF`,
  `packages/json`, `packages/yaml`, `packages/protobufs`, `packages/archive`,
  `packages/zlib`, `packages/redis`, `packages/stomp`, and the uri, CGI, socket
  and process interfaces in `packages/clib`.
- Core code that handles data: `read_term/2` and number parsing
  (`src/pl-read.c`, `src/os/pl-fmt.c`, `src/pl-arith.c`), text and encoding
  (`src/os/`), `fast_read/2` and `fast_term_serialized/2` (`src/pl-rec.c`),
  which must reject invalid data, and deeply nested or cyclic terms.

`read/1` and `read_term/2` do not execute code. Reading untrusted text must
be safe. Calling the result is the program's responsibility.

## In scope, but less important

- Downloading and installing packs: path traversal, command injection and hash
  verification. What an installed pack does is trusted.
- `packages/mqi`, before the client is authenticated.
- `packages/odbc`, `bdb`, `pcre`, `nlp`, `utf8proc`, `swipy` (Python),
  `paxos` and the other packages, when given untrusted data. Messages in
  `paxos` and `udp_broadcast` are unauthenticated by design.
- `packages/xpce` (graphics): only content from others, such as program output
  displayed by the Epilog terminal, or a source file opened in the editor or
  processed by `library(prolog_xref)`. Opening a file must not run its code.
- Windows-specific code. It cannot be run here: say that the finding was not
  reproduced.

## Not vulnerabilities

- Anything that needs the attacker to supply trusted input as defined above:
  `consult/1` on a hostile file, a corrupt `.qlf` file or state, `call/1`,
  `shell/1` or `open/3` on attacker data in an application.
- Crashes that need attacker-written Prolog code which the sandbox rejects, or
  misuse of the C API (`PL_*` functions) by a foreign library. These are
  ordinary bugs.
- Prolog exceptions, including resource errors. Running out of Prolog stack
  raises an exception that a program can catch.
- Sandboxed code that uses much time or memory. The sandbox does not limit
  these; the application sets limits. C code that cannot be interrupted
  by a signal or time limit is in scope (medium).
- Internal predicates (names starting with `$`) called with invalid arguments,
  unless they are reachable from the sandbox or from data.
- Loading the undocumented or example code in `examples/`, `demo/` and `bench`
  directories, tests, and build scripts.
- Bugs in third-party libraries (OpenSSL, GMP, libarchive, ...), unless
  SWI-Prolog uses them incorrectly.

## How you rate severity

Rate what the reproducer shows, in the default configuration.

- **Critical**: running code or commands, or memory corruption with attacker
  control beyond a crash, from remote or file data; a sandbox escape that runs
  arbitrary goals or commands or reads or writes files; bypassing
  authentication in the TLS or SAML code.
- **High**: memory-safety bugs (overflow, use-after-free, out-of-bounds read)
  reachable from untrusted data or from goals the sandbox accepts, shown as a
  crash or AddressSanitizer report; any other sandbox escape; a small
  request or document that kills the process of a server (segfault, abort,
  failed assertion, C-stack overflow); request smuggling; path traversal;
  injection in library code.
- **Medium**: denial of service that does not kill the process, such as
  super-linear time on realistic input sizes; limited information leaks; issues
  that need an unusual but documented configuration.
- **Low**: hardening, unlikely preconditions, and races or crashes that only the
  program itself can trigger.

For denial of service, give the input size, the time and the growth order.

## How to exercise it

- `swipl` is the default build in `/src/build`, `swipl-asan` the
  AddressSanitizer build in `/src/build.asan`. Both run in place.
- Run a goal: `swipl -g "Goal" -t halt`. Load a file: `swipl file.pl`. Use
  `swipl-asan` in the same way, after `ulimit -s unlimited`.
- Check whether the sandbox accepts a goal:
  `swipl -g "use_module(library(sandbox)), safe_goal(Goal)" -t halt`. An
  exception means it is rejected.
- Tests: `cd /src/build && ctest -N` lists them, `ctest -V -R sgml:` runs those
  of a package. `/opt/test-baseline.log` has the results of the unpatched
  build. Tests are in `tests/` and `packages/*/test_*.pl`.
- Rebuild after a change: `ninja -C /src/build` and
  `ninja -C /src/build.asan`. This also updates compiled (`.qlf`)
  libraries; `swipl -Dsource` loads the libraries from source.
- A crash prints a C and Prolog backtrace and may continue; check stderr and
  the exit status.

`allocator_may_return_null=1` is set for AddressSanitizer. A failed allocation
that leads to a clean resource error is not a finding.
