# Threat model

## Project summary

GNU Networking Utilities (Inetutils) are the traditional network
clients, servers and utilities.  Included are ftp, hostname, ifconfig,
inetd, logger, ping, rsh, rlogin, talk, telnet, tftp, syslogd,
traceroute, whois, and dnsdomainname.

## Project specific details

### Directory Structure

Small tools are in `src/` and bigger tools have their own
sub-directory.  Documentation lives in `doc/` and self-tests in
`tests/`.

Note the gnulib/ directory is a separate project which will be
analyzed independently, so only report issues there that directly
affects this project.

## Security sensitive aspects

Many of these programs make network connections without
encryption/authentication, and thus all external data must be regarded
as potentially malicious and untrusted.  Some utilities parse inputs
from the user.  Some utilities read/write local file system, and must
not do in any vulnerable way (e.g., symlink attack, symlink
redirection race conditions).

## How to act on a vulnerability

Ideally a simple command line reproducer should be given in the summary.
Also if proposing a patch, ideally a test would be provided
as that can more robustly and concisely detail the issue.
