# Threat model

## Project summary

Libidn is a package for internationalized string handling based on the
Stringprep, Punycode, IDNA2003 and TLD specifications.

## Project specific details

The project provides a shared library libidn.so and static library
libidn.a with the public API declared in header files stringprep.h
idna.h punycode.h idn-free.h pr29.h and tld.h.

### Directory Structure

The core library is in `lib/` and the command-line tool is in `src/`,
the remaining files are self-tests, documentation, etc.

Note the gnulib/ directory is a separate project which will be
analyzed independently, so only report issues there that directly
affects this project.

## Security sensitive aspects

The library does not access the network on its own, but the API
receives data that may be untrusted and malicious.

## How to act on a vulnerability

Ideally a simple command line reproducer should be given in the summary.
Also if proposing a patch, ideally a test would be provided
as that can more robustly and concisely detail the issue.
