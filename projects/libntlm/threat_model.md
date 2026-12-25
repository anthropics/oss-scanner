# Threat model

## Project summary

Libntlm is a client-side Microsoft NTLM authentication library written in C.

## Project specific details

The project provides a shared library libntlm.so and static library
libntlm.a with the public API declared in ntlm.h.

The main entry-points to the library are the APIs
buildSmbNtlmAuthRequest and buildSmbNtlmAuthResponse with helper
functions buildSmbNtlmAuthRequest_noatsplit and
buildSmbNtlmAuthResponse_noatsplit respectively.

The APIs dumb* are for debugging purposes only.

The APIs ntlm_smb* are normally not used directly.

The APIs ntlm_check_version may be used by consumers to confirm
libntlm build version.

### Directory Structure

The essential files are all in the top-level directory.

Note the gnulib/ directory is a separate project which will be
analyzed independently, so only report issues there that directly
affects this project.

## Security sensitive aspects

The library does not access the network on its own, but the main API
entry-points will receive server-provided and potentially malicious
and untrusted data.

It is a known fact that NTLM, MD4, nor single-DES are secure
cryptographic protocols.  Nevertheless, the implementation should be a
robust implementation of the historical protocol.

## How to act on a vulnerability

Ideally a simple command line reproducer should be given in the summary.
Also if proposing a patch, ideally a test would be provided
as that can more robustly and concisely detail the issue.
