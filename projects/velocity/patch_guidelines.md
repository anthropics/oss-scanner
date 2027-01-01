# How we would like patches made

- Patch against the default branch.
- Keep the `api/` module compatible and add no dependencies.
- Follow the surrounding style. Checkstyle (Google style) and Spotless (license headers, unused
  imports) fail the build.
- Where practical and not unnecessary, add a small test under `proxy/src/test/`.
