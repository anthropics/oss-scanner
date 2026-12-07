# Threat model

## What this project does and where untrusted input enters
Stratisd is a storage management daemon for Linux that provides ZFS/Btrfs-style features using Linux's devicemapper subsystem and XFS filesystem. It exposes a D-Bus API for managing storage pools and filesystems.

Stratisd is a CRITPATH package in Fedora (critical path packages that require special attention) and is distributed primarily through Fedora RPM repositories rather than crates.io. The project's impact should be measured by Fedora package downloads and enterprise deployments rather than crates.io metrics.

Untrusted input enters primarily through:
- D-Bus API calls from external clients
- Block device operations and metadata parsing
- Configuration files and device identifiers

## Components that matter most / least
- **High priority**: D-Bus API handlers, block device management, devicemapper integration, cryptographic operations (for encrypted devices)
- **Medium priority**: XFS filesystem interaction, metadata parsing and storage
- **Lower priority**: CLI tools and utilities (they interface through the same D-Bus API)

## How to exercise it
- The main daemon binary is built at `target/debug/stratisd`
- There are a number of Rust tests that can be run using any of the test-* targets in the stratisd Makefile.
- Python-based tests require Python to be installed and must be run from the tests/client-dbus subdirectory using any
  of the test-* targets in the Makefile in that directory.
- D-Bus usage is documented in the files at stratis-storage.github.io/{manager.xml,pool.xml,blockdev.xml,filesystem.xml}

## How you rate severity
- **Critical**: Remote code execution, privilege escalation, or data corruption vulnerabilities accessible via D-Bus API
- **High**: Memory safety issues (use-after-free, buffer overflows, double free) in parsing or device management code that could lead to code execution or data loss
- **High**: Cryptographic vulnerabilities that could expose encrypted data
- **Medium**: Denial of service vulnerabilities requiring D-Bus access, panics or crashes from malformed input
- **Medium**: Information disclosure of sensitive metadata or device information
- **Low**: Issues requiring local root access or that only affect logging/diagnostics

## Anything to leave alone
- Dependencies on specific Linux kernel versions or devicemapper features are expected behavior, not vulnerabilities
- Performance optimizations in device I/O paths may have specific assumptions about device behavior
