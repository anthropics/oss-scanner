# Threat model: Apache Traffic Server

Our security model is in SECURITY.md at the top of the repository. This file restates it for the scanner.

## What this project does and where untrusted input enters
- Apache Traffic Server is a caching HTTP proxy server written in C and C++ (C++20 on master), with OpenSSL or BoringSSL for TLS.
- Untrusted input is the network traffic the proxy handles.

## Components that matter most
- The core proxy: HTTP/1.1 and HTTP/2 parsing, TLS, the cache, and remapping.
- Every plugin we ship, including those under plugins/experimental.

## Out of scope
- HTTP/3 and QUIC. They are still experimental.
- Anything that needs control of the Traffic Server binaries, scripts or configuration files. Administrators are trusted.
- Security-sensitive information that is logged because the logging configuration was changed, in particular with debug logging enabled.

## How to exercise it
- The image builds master with the dev-asan CMake preset (Debug with AddressSanitizer) into /src/build-dev-asan, with the experimental plugins, and installs it under /opt/ats.
- Unit tests run with ctest in /src/build-dev-asan.
- The end-to-end tests are under tests/. They are not set up in this image.
- tests/fuzzing holds fuzz targets for several parsers. They show where each parser takes its input. They are not built in this image.

## Branches
- This enrolment scans master, the upcoming 11.0 release. 10.2.x is the current release branch and 9.2.x the older release branch we still support. 10.1.x and older are end of life.
