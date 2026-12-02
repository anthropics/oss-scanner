# Threat model

## What this project does and where untrusted input enters

p4-mothership is a Claude Code plugin marketplace: a catalog (`.claude-plugin/marketplace.json`) and the plugins it
lists under `vibe5/plugins/`, temportal and skillex. A plugin is a `hooks/hooks.json`, POSIX sh scripts that need
sh, awk and git (temportal also uses curl), and for skillex two skills, which are Markdown an agent reads. The
scripts run on a developer's machine with that developer's privileges, when Claude Code fires a hook or when an
agent runs one of them.

- **temportal** (`scripts/temportal.sh`) makes a project's `.claude/` directory a git repository of its own and
  commits it at the end of each turn and session. Its hooks run at the session's start, on every prompt, after
  every batch of tool calls, at the turn's end and at the session's end. It keeps `.claude/temportal/rubric.md`.
- **skillex** (`skills/skill/scripts/skill.sh`, `skills/plugin/scripts/plugin.sh`, and `scripts/rubric.sh`, which
  both source) keeps `.claude/skillex/rubric.md` and clones skills and plugins from upstream into the active repo's
  `.claude/skills/<name>/`.

Untrusted input enters in these places:

- **Hook input on stdin.** Claude Code passes each hook a JSON object, and the scripts parse it with sh, sed and
  awk, with no JSON parser. It holds the prompt the user typed, the tool calls an agent made and their inputs, the
  working directory and the path of the session's transcript. An agent can be steered by a prompt injection, so the
  tool calls and their inputs are attacker-influenced.
- **skillex's `PreToolUse` hook** (`plugin.sh hook-tool`) reads a Bash command from that input and answers whether
  Claude Code may run it with no permission prompt. It is meant to allow a command that does no more than run
  `skill.sh` or `plugin.sh`.
- **Session transcripts.** temportal reads the JSON-lines transcripts of the project's earlier sessions for the
  sentences the user typed and the calls the model made, and writes what recurs into its indexes and into notes it
  prints into a session's context. A transcript holds text from anything a session read.
- **The working directory.** The scripts read the repository a session starts in: file names, branch names, remote
  URLs, `.git/config`, and the contents of `.claude/` (settings, rules, the rubrics). A cloned repository is not
  trusted, and a `SessionStart` hook runs in it before the user has done anything.
- **Upstream repositories.** `skill.sh` fetches `https://github.com/anthropics/skills` (or what
  `SKILLEX_SKILL_SOURCE` names) and reads skill folder names and `SKILL.md` front matter. `plugin.sh` fetches
  `https://github.com/anthropics/claude-plugins-official` (or what `SKILLEX_PLUGIN_SOURCE` names) and reads its
  `.claude-plugin/marketplace.json`; an entry of that catalog can point at any other repository, which `plugin.sh`
  then clones. Names, URLs, refs, paths and front matter from upstream are untrusted.
- **A cloned plugin.** `plugin.sh` enables a clone by running `claude plugin enable ... --scope local`, with no
  person asked. A clone is meant to arrive disabled, and what it holds (hooks, MCP and LSP servers, `bin/`,
  settings) is meant to be reported before it is enabled.
- **Fetched pages.** temportal fetches Claude Code's reference pages with curl from
  `https://code.claude.com/docs/en` (or what `TEMPORTAL_DOCS_BASE` names) and reads items out of them with awk.
- **Environment variables** named `SKILLEX_*`, `TEMPORTAL_*`, `CLAUDE_PLUGIN_ROOT`, `CLAUDE_PROJECT_DIR`,
  `CLAUDE_CONFIG_DIR` and `HOME`. These are the user's own and are trusted. Claude Code also fills the environment
  from the `env` block of the project's `.claude/settings.json`, which a cloned repository can supply.

## Components that matter most / least

- Most: `vibe5/plugins/temportal/scripts/temportal.sh`, `vibe5/plugins/skillex/skills/plugin/scripts/plugin.sh`,
  `vibe5/plugins/skillex/skills/skill/scripts/skill.sh`, `vibe5/plugins/skillex/scripts/rubric.sh`, and each
  plugin's `hooks/hooks.json`.
- Also in scope: `vibe5/plugins/temportal/assets/pre-push.tmpl`, a git pre-push hook temportal installs in
  `.claude/`'s repository to refuse a push whose commits hold credential-like values.
- Also in scope: `.github/workflows/`, for what a pull request from a fork can make them do.
- Least: `.github/pages/`, `docs/`, `src/` and `tests/`, which are a static site and prose. The `SKILL.md` and
  `references/` files are instructions for an agent, not code.

## How to exercise it

- The tests are `vibe5/tests/temportal/temportal.test.sh` and, under `vibe5/tests/skillex/`, `skill.test.sh`,
  `plugin.test.sh` and `rubric.test.sh`. Run each with `sh`. They build every repository they touch under a
  temporary directory with a `HOME` of their own, and need no network. They show how to set up a project, a nested
  `.claude/` repository, a local upstream, a directory of reference pages in place of the network, and a stub in
  place of the `claude` command (`SKILLEX_CLAUDE`).
- Each script takes a mode as its first argument. temportal's hook modes are `session-start`, `docs`, `prompt`,
  `batch`, `stop` and `session-end`, and each reads its hook's JSON on stdin; `TEMPORTAL_SYNC=1` runs in the
  foreground what they otherwise start in the background. skillex's are `hook-session` and `hook-tool`, for example
  `printf '%s' '{"tool_name":"Bash","tool_input":{"command":"sh /x/plugin.sh status; id"}}' | sh plugin.sh hook-tool`.
- `status`, `plan`, `signals`, `catalog`, `search` and `show` report; `assess` and `apply` write.
- Point skillex at a local repository with `SKILLEX_SKILL_SOURCE=/path/to/repo` or
  `SKILLEX_PLUGIN_SOURCE=/path/to/repo` to feed it hostile skill names or a hostile catalog, and temportal at a
  local directory of pages with `TEMPORTAL_DOCS_BASE=/path/to/dir`.

## How you rate severity

- Critical: content that the user did not write (a repository they cloned, an upstream repository or catalog, a
  fetched page, a transcript, a hook's JSON input) makes a script run a command of the attacker's choosing, with no
  further action by the user than starting a session, typing a prompt or running a skill.
- Critical: a Bash command that does more than run `skill.sh` or `plugin.sh` and that `hook-tool` allows with no
  permission prompt.
- High: the same content makes a script write, overwrite or delete a file outside the project's root and its
  `.claude/` directory (path traversal through a name, a symlink that is followed, an unquoted expansion), or makes
  git or curl run with an attacker-chosen option or config.
- High: a plugin that `plugin.sh` enables although it did not arrive disabled, or whose hooks, servers or `bin/`
  were not reported before it was enabled.
- High: temportal stages, commits or pushes in the repository around the project, or pushes `.claude/`'s. It is
  meant to add one line to the outer repository's local exclude file and do nothing else there, and never to push.
- High: a way past the pre-push credential check that needs no `--no-verify`, when the check would have matched the
  value.
- Medium: a hook prints attacker-chosen text into the session's context as if the plugin said it, beyond the
  sentences and calls temportal is meant to quote.
- Medium: a workflow in `.github/workflows/` that a pull request from a fork can use to reach a secret or a token
  with write access.
- Low: a hook or script that can be made to hang, fail or print a wrong status.

## Anything to leave alone

- A user who sets a `SKILLEX_*` or `TEMPORTAL_*` variable in their own environment to something hostile is
  attacking themself.
- temportal commits what is in `.claude/`, which can include local settings and memory. That is its design, and the
  pre-push check is the guard on it. The check is a pattern match and makes no claim to find every credential: a
  credential it has no pattern for is not a finding; a pattern it has that can be slipped past is.
- That `plugin.sh` enables a plugin from the upstream catalog with no person asked is its design; a plugin from
  anywhere else enabled that way is a finding.
- Behaviour of Claude Code itself, of git and curl, and of the skills and plugins that upstream holds is out of
  scope.
