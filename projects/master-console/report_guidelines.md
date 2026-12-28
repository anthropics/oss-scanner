# How we would like reports written

## Layout and length
- Keep each report concise (ideally under one page) with these sections in order: Summary, Affected files and hook/script paths, Reproduction, Threat-model severity, and Suggested fix.
- Cover one distinct root cause per report.

## What every report should state
- Name the exact file path(s), function or guard hook name, and shell context (Bash, PowerShell, or both) where the issue triggers.
- State the attacker's starting position (for example, an untrusted tool command, repository file, or hook input) and the minimal command or input that reproduces the behavior.
- Provide a self-contained reproduction command or Node test snippet that runs offline inside the repository container with zero network access.
- Map the finding's severity directly to the categories defined in oss-scanner/threat_model.md (referencing which boundary is crossed).

## Style
- Write in plain English with short paragraphs and bullet points; avoid wide Markdown tables.
- Start the report title with the component or guard name (for example, "guard-hook: ...").
