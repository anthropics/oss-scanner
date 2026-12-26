# Report guidelines

## Layout and length

Keep each report focused on one root cause. Prefer a concise report with these sections: Summary, Severity and impact, Affected versions and configuration, Attacker prerequisites, Vulnerable entry point, Reproduction, Root cause, and Suggested remediation.

## What every report should state

Identify the exact public API, parser, CLI command, serialized format, and source path involved. State whether the input is attacker-controlled, what privilege or account state is required, whether a mnemonic/passphrase/private key is needed, and what a successful exploit obtains or changes. Include a minimal deterministic reproducer and expected-versus-observed behavior. Distinguish Majik Key code from upstream dependency behavior.

## Style

Use precise, neutral language. Avoid speculative impact, generic cryptographic advice, and claims of independent audit findings without evidence. Redact secrets from logs and examples. Mention relevant compatibility and migration consequences.
