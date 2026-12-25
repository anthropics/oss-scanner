# Threat model

## Project summary

GNU SASL is an implementation of the Simple Authentication and
Security Layer (SASL) framework and a few common SASL mechanisms.
SASL is used by network servers (e.g., IMAP, SMTP, XMPP) to request
authentication from clients, and in clients to authenticate against
servers.

## Project specific details

The project provides a shared library libgsasl.so and static library
libgsasl.a with the public API declared in header file gsasl.h
gsasl-mech.h and gsasl-version.h.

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
