# How we would like reports written

## Layout and length
- Plain text or simple Markdown, about one page. Sections in this order:
  Summary, Threat model, Affected versions, Reproduction, Impact, Suggested fix.
- One root cause per report.

## What every report should state
- Title starting with the subsystem as used in Node.js commit messages
  (`http`, `http2`, `tls`, `crypto`, `permission`, `src`, `deps`, ...).
- Threat model: which untrusted element from `SECURITY.md` the attacker
  controls, the public, stable API the application uses, and why the
  application's use is correct. Quote the sentence of `SECURITY.md` or of the
  API documentation that makes this a vulnerability. If a non-vulnerability
  example in `SECURITY.md` looks close, say why it does not apply.
- The commit of `main` tested, and the release lines believed affected.
- Whether a default build and default options are enough. List every flag,
  option or environment variable needed.
- A minimal, self-contained proof of concept that runs against the built
  `node` with no third-party modules and no network beyond loopback, and the
  observed output (crash trace, ASan report, or the diverging bytes).
- For DoS: go through each DoS criterion in `SECURITY.md`, and give attacker
  cost against server cost with numbers (bytes sent, memory, CPU time).
- For bugs in `deps/`: the dependency, its version, and whether the upstream
  project has already fixed it.
- A CVSS 3.1 vector with a one-line reason.

## Style
- State facts and show evidence. No speculation about impact that the proof
  of concept does not demonstrate, and no general security advice.
