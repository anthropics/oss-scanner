# Patch guidelines for Octra WebCLI

## Size and scope of a fix
- Keep fixes minimal and targeted to the root cause. Fix shared validation helpers when multiple call sites share the same defective check, without unrelated refactoring.
- Do not introduce new third-party dependencies (`webcli` deliberately minimizes vendor libraries).

## Code style
- Follow existing C++17 (GCC/Clang), C, and vanilla JavaScript conventions in the touched file.
- Preserve existing `SPDX-License-Identifier: BSD-3-Clause` headers.
- Keep comments brief and only explain non-obvious invariants or security checks.
- Ensure patches compile cleanly with `OCTRA_SKIP_AUTOSETUP=1 make` without new compiler warnings.

## Tests
- Include a minimal standalone regression test or check script demonstrating the failure before the patch and passing behavior after the patch.

## Branch and commit message
- Target the `main` branch.
- Use a short imperative subject line with a component prefix (for example, `http: enforce Host header check on loopback API` or `pvac: validate edge count before allocation`).
