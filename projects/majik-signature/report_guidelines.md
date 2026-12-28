# Report guidelines

## Layout and length
Report one root cause per issue. Use Summary, Severity and impact, Affected versions, Attacker prerequisites, Entry point, Reproduction, Root cause, and Suggested remediation.

## Required evidence
Identify the exact public API, parser, file format, CLI command, source path, and affected version or commit. State the trust boundary and attacker-controlled input, required privileges or key state, expected versus observed behavior, and a minimal reproducible case. Quantify the confidentiality, integrity, authenticity, or availability impact.

## Style
Use precise, neutral language. Separate demonstrated vulnerabilities from hardening suggestions and upstream dependency defects. Do not infer trust, signer identity, or compromise beyond what the reproduction establishes. Redact all real keys, mnemonics, passphrases, and sensitive payloads.
