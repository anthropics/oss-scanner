# Threat model

## What this project does and where untrusted input enters

p4-mothership is a Claude Code plugin marketplace: a catalog (`.claude-plugin/marketplace.json`) and the plugins it
lists under `lbiza/plugins/`. Each plugin is a skill (Markdown an agent reads), a `hooks/hooks.json`, and one POSIX
sh script that needs sh and git alone. The scripts run on a developer's machine with that developer's privileges,
either when an agent runs the skill or when Claude Code fires a hook.

Untrusted input enters in these places:

- **Hook input on stdin.** Claude Code passes each hook a JSON object. The `PreToolUse` hook of temportal
  (`quickstart.sh hook-pretooluse`) reads tool input from it: file paths an agent wants to write and shell commands
  an agent wants to run. An agent can be steered by a prompt injection, so these strings are attacker-influenced.
  The scripts parse this JSON with sh and sed, with no JSON parser.
- **The working directory.** The scripts read the repository a session starts in: file names, branch names, remote
  URLs, `.git/config`, the contents of `.claude/` (settings, rules, a rubric). A cloned repository is not trusted,
  and a `SessionStart` hook runs in it before the user has done anything.
- **An upstream repository.** skillex fetches `https://github.com/anthropics/skills` (or what `SKILLEX_SOURCE`
  names) and reads skill folder names and `SKILL.md` front matter from it, then clones chosen skills into
  `.claude/skills/<name>/`. Names and front matter from upstream are untrusted.
- **Environment variables** such as `SKILLEX_SOURCE`, `SKILLEX_BRANCH`, `SKILLEX_CACHE`, `CLAUDE_PLUGIN_ROOT` and
  `HOME`. These are the user's own and are trusted.

## Components that matter most / least

- Most: `lbiza/plugins/temportal/skills/claude-directory/scripts/quickstart.sh` and
  `lbiza/plugins/skillex/skills/skillex/scripts/skillex.sh`, and each plugin's `hooks/hooks.json`.
- Also in scope: `lbiza/plugins/temportal/skills/claude-directory/assets/pre-push.tmpl`, a git pre-push hook the
  quickstart installs to refuse a push whose commits hold credential-like values, and the other templates in
  `assets/`, which the quickstart writes into a project.
- Also in scope: `.github/workflows/`, for what a pull request from a fork can make them do.
- Least: `docs/`, `pages/` and `src/`, which are a static site and prose. The `SKILL.md` and `references/` files are
  instructions for an agent, not code.

## How to exercise it

- `sh lbiza/tests/temportal/quickstart.test.sh` and `sh lbiza/tests/skillex/skillex.test.sh` build every repository
  they touch under a temporary directory with a `HOME` of their own, and need no network. They show how to set up a
  project, a nested `.claude/` repository and a local upstream.
- Each script takes a mode as its first argument. `status`, `plan`, `signals`, `catalog` and the `hook-*` modes
  change nothing; `apply` and `score` write. A hook mode reads its JSON from stdin, for example
  `printf '%s' '{"tool_name":"Write","tool_input":{"file_path":"/root/.claude/x"}}' | sh quickstart.sh hook-pretooluse`.
- Point skillex at a local repository with `SKILLEX_SOURCE=/path/to/repo` to feed it hostile skill names.

## How you rate severity

- Critical: content that the user did not write (a repository they cloned, the upstream skills repository, a hook's
  JSON input) makes a script run a command of the attacker's choosing, with no further action by the user than
  starting a session or running the skill.
- High: the same content makes a script write, overwrite or delete a file outside the project's root and its
  `.claude/` directory (path traversal through a skill name, a symlink that is followed, an unquoted expansion), or
  makes git run with an attacker-chosen option or config.
- High: a way past the pre-push credential check that needs no `--no-verify`, when the check would have matched the
  value.
- Medium: a way to make the `PreToolUse` hook allow a write to `~/.claude` that it is meant to stop, or to make a
  hook print attacker-chosen text into the session's context as if the plugin said it.
- Medium: a workflow in `.github/workflows/` that a pull request from a fork can use to reach a secret or a token
  with write access.
- Low: a hook or script that can be made to hang, fail or print a wrong status.

## Anything to leave alone

- A user who sets `SKILLEX_SOURCE` or another environment variable to something hostile is attacking themself.
- The pre-push check is a pattern match and makes no claim to find every credential. A credential it has no pattern
  for is not a finding; a pattern it has that can be slipped past is.
- The hooks are a guard against an agent's mistake, not a sandbox. That an agent with a shell can write to
  `~/.claude` by a route the hook does not watch is known.
- Behaviour of Claude Code itself, of git, and of the skills in `anthropics/skills` is out of scope.
