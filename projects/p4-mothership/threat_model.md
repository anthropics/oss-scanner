# Threat model

## What this project does and where untrusted input enters

p4-mothership is a Claude Code plugin marketplace: a catalog (`.claude-plugin/marketplace.json`) and the plugins it
lists under `vibe5/plugins/`: temportal, skillex and plugio. Each plugin is a skill (Markdown an agent reads), a
`hooks/hooks.json`, and one POSIX sh script that needs sh, awk and git alone. The scripts run on a developer's machine with that developer's privileges,
either when an agent runs the skill or when Claude Code fires a hook.

Untrusted input enters in these places:

- **Hook input on stdin.** Claude Code passes each hook a JSON object. The `PreToolUse` hook of temportal
  (`quickstart.sh hook-pretooluse`) reads tool input from it: file paths an agent wants to write and shell commands
  an agent wants to run. An agent can be steered by a prompt injection, so these strings are attacker-influenced.
  plugio's `PreToolUse` hook (`plugio.sh hook-tool`) reads a Bash command from it and answers whether Claude Code
  may run that command with no permission prompt: it is meant to allow a command that does no more than run
  plugio's own script. The scripts parse this JSON with sh, sed and awk, with no JSON parser.
- **The working directory.** The scripts read the repository a session starts in: file names, branch names, remote
  URLs, `.git/config`, the contents of `.claude/` (settings, rules, a rubric). A cloned repository is not trusted,
  and a `SessionStart` hook runs in it before the user has done anything.
- **An upstream repository.** skillex fetches `https://github.com/anthropics/skills` (or what `SKILLEX_SOURCE`
  names) and reads skill folder names and `SKILL.md` front matter from it, then clones chosen skills into
  `.claude/skills/<name>/`. plugio fetches `https://github.com/anthropics/claude-plugins-official` (or what
  `PLUGIO_SOURCE` names), reads its `.claude-plugin/marketplace.json`, and clones chosen plugins into
  `.claude/skills/<name>/`; an entry of that catalog can point at any other repository, which plugio then clones.
  Names, URLs, refs, paths and front matter from upstream are untrusted.
- **A cloned plugin.** plugio enables a clone by running `claude plugin enable ... --scope local`, with no person
  asked. A clone is meant to arrive disabled, and what it holds (hooks, MCP and LSP servers, `bin/`, settings) is
  reported before it is enabled.
- **Environment variables** such as `SKILLEX_SOURCE`, `SKILLEX_BRANCH`, `SKILLEX_CACHE`, `PLUGIO_SOURCE`,
  `PLUGIO_BRANCH`, `PLUGIO_CACHE`, `PLUGIO_CLAUDE`, `CLAUDE_PLUGIN_ROOT` and `HOME`. These are the user's own and
  are trusted. skillex and plugio also read the `env` block of the active repo's `.claude/settings.json` and
  `.claude/settings.local.json`, which a cloned repository can supply.

## Components that matter most / least

- Most: `vibe5/plugins/temportal/skills/claude-directory/scripts/quickstart.sh`,
  `vibe5/plugins/skillex/skills/skillex/scripts/skillex.sh` and
  `vibe5/plugins/plugio/skills/plugio/scripts/plugio.sh`, and each plugin's `hooks/hooks.json`.
- Also in scope: `vibe5/plugins/temportal/skills/claude-directory/assets/pre-push.tmpl`, a git pre-push hook the
  quickstart installs to refuse a push whose commits hold credential-like values, and the other templates in
  `assets/`, which the quickstart writes into a project.
- Also in scope: `.github/workflows/`, for what a pull request from a fork can make them do.
- Least: `.github/pages/`, `docs/`, `src/` and `tests/`, which are a static site and prose. The `SKILL.md` and `references/` files are
  instructions for an agent, not code.

## How to exercise it

- `sh vibe5/tests/temportal/quickstart.test.sh`, `sh vibe5/tests/skillex/skillex.test.sh` and
  `sh vibe5/tests/plugio/plugio.test.sh` build every repository they touch under a temporary directory with a `HOME`
  of their own, and need no network. They show how to set up a project, a nested `.claude/` repository and a local
  upstream. plugio's test runs a stub in place of the `claude` command, named by `PLUGIO_CLAUDE`.
- Each script takes a mode as its first argument. `status`, `plan`, `signals`, `catalog`, `search` and the `hook-*`
  modes change nothing; `apply` and `score` write. A hook mode reads its JSON from stdin, for example
  `printf '%s' '{"tool_name":"Write","tool_input":{"file_path":"/root/.claude/x"}}' | sh quickstart.sh hook-pretooluse`.
- Point skillex or plugio at a local repository with `SKILLEX_SOURCE=/path/to/repo` or `PLUGIO_SOURCE=/path/to/repo`
  to feed it hostile skill names or a hostile catalog.

## How you rate severity

- Critical: content that the user did not write (a repository they cloned, the upstream skills repository, a hook's
  JSON input) makes a script run a command of the attacker's choosing, with no further action by the user than
  starting a session or running the skill.
- High: the same content makes a script write, overwrite or delete a file outside the project's root and its
  `.claude/` directory (path traversal through a skill name, a symlink that is followed, an unquoted expansion), or
  makes git run with an attacker-chosen option or config.
- High: a way past the pre-push credential check that needs no `--no-verify`, when the check would have matched the
  value.
- Critical: a Bash command that does more than run plugio's own script and that plugio's `hook-tool` allows with no
  permission prompt.
- High: a plugin that plugio enables although it did not arrive disabled, or whose hooks, servers or `bin/` were
  not reported before it was enabled.
- Medium: a way to make temportal's `PreToolUse` hook allow a write to `~/.claude` that it is meant to stop, or to make a
  hook print attacker-chosen text into the session's context as if the plugin said it.
- Medium: a workflow in `.github/workflows/` that a pull request from a fork can use to reach a secret or a token
  with write access.
- Low: a hook or script that can be made to hang, fail or print a wrong status.

## Anything to leave alone

- A user who sets `SKILLEX_SOURCE`, `PLUGIO_SOURCE` or another environment variable to something hostile is attacking themself.
- The pre-push check is a pattern match and makes no claim to find every credential. A credential it has no pattern
  for is not a finding; a pattern it has that can be slipped past is.
- The hooks are a guard against an agent's mistake, not a sandbox. That an agent with a shell can write to
  `~/.claude` by a route the hook does not watch is known.
- Behaviour of Claude Code itself, of git, and of the skills and plugins that upstream holds is out of scope. That plugio enables a plugin from the
  official catalog with no person asked is its design; a plugin from anywhere else enabled that way is a finding.
