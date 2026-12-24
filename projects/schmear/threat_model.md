# Threat model

## What this project does and where untrusted input enters
schmear is a Node/TypeScript CLI and stdio MCP server that runs coding tasks on the user's own AI agent CLIs (Claude Code, Codex, Grok, Antigravity, OpenCode, Cursor) and picks the subscription by remaining quota. It runs as the local user and opens no port. Untrusted input: MCP `delegate`/`usage` arguments, output of the agent CLIs and ACP adapters, provider HTTP responses, browser cookie databases during an opt-in import, and files in a repository a worker runs in.

`docs/safety.md` is the full threat model and `SECURITY.md` the policy. Read both first.

## Components that matter most / least
Most: stored credentials and sessions (`src/keystore.ts`, `src/cookies.ts`, `src/browser-login.ts`, `src/google.ts`, `src/console.ts`), credit spending and routing (`src/credit.ts`, `src/router.ts`), the worker environment and permissions (`src/acp.ts`, `src/agents/`), config writes into other tools (`src/init.ts`, `src/hosts.ts`), release workflows (`.github/workflows/`).
Least: the menu bar app (`macos/`) and tray app (`linux/`), which only run the CLI. Both are still in scope. The macOS app cannot be built in this image.

## How to exercise it
`node --test test/*.test.ts` runs offline with fake agents. `node src/cli.ts --help` lists the commands. No provider login exists in the image.

## How we rate severity
High or critical: routing work into paid overage or spending credit the user did not agree to; a key, token or cookie that is logged, persisted outside its documented store, or readable by another user; a stripped billing variable reaching a worker; code execution by someone who does not already run code as the user.
Medium: the same effects needing an unusual local setup.

## Out of scope
- What a worker does under its own CLI's permission mode and sandbox, including work a sandboxed or read-only driver could not do itself.
- A Codex worker trusting its cwd, so a repository's `.codex/config.toml` takes effect without a trust prompt.
- A worker reaching `delegate` despite the recursion guard, which is not a security boundary.
- Attacks that require already running code as the same user.
