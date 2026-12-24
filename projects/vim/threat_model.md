# Threat model

Based on the Vim Vulnerability Disclosure Policy, https://www.vim.org/security-policy.php

## What this project does and where untrusted input enters

Vim is a text editor. The main threat is a user opening a file they did not write
(downloaded, received by mail, checked out from a repository) and that file doing
something the user did not ask for. The user is assumed to run Vim with default settings
(or with `defaults.vim`, i.e. `filetype plugin indent on` and `syntax on`) and to only
open, view, navigate and edit the file. Anything the user explicitly runs (`:source`,
`:!cmd`, executing a macro, calling a function) is trusted.

Untrusted input:
- The contents of any edited file, including its name and path.
- Modelines in such a file (`'modeline'` is on by default, except for root;
  `'modelineexpr'` is off by default). Options that must not be settable from a modeline
  are marked `P_SECURE` / `P_MLE` in `src/optiondefs.h`; expressions evaluated for
  modeline-set options must run in the sandbox.
- Files Vim reads implicitly because of the edited file or the current directory:
  tags files, spell files, swap files left by someone else, `.exrc`/`.vimrc` in the
  current directory when `'exrc'` is set (they then run under `'secure'`).
- Archives and compressed files opened through the bundled runtime plugins
  (`zip.vim`, `tar.vim`, `gzip.vim`), and URLs and remote listings handled by netrw.
- Filetype plugins, syntax and indent scripts shipped in `runtime/` that act on buffer
  contents when a file is opened.
- Input to `xxd` (both dump and `-r` reverse mode).
- Output of programs shown in the `:terminal` window (escape sequences), and data
  received over channels when a plugin uses them.

Security boundaries that must hold:
- The `:sandbox` and `'secure'` restrictions.
- Restricted mode (`-Z`, `rvim`): no shell commands, no external filters, no
  interpreter-based escapes (Lua, Python, Perl, Ruby, Tcl, ...).
- Security-related options cannot be changed from places that may not change them
  (modelines, sandboxed code).
- On Windows, executables must not be picked up from the current directory when that
  was not intended.

## Components that matter most / least

In scope (Vim is a CVE Numbering Authority for these): Vim itself (`src/`), `xxd`
(`src/xxd/`), and the runtime files distributed with Vim (`runtime/`).

Matters most:
- Modeline parsing and option setting (`src/option.c`, `src/optionstr.c`,
  `src/optiondefs.h`, `src/buffer.c`), and the sandbox/secure checks
  (`check_secure()`, `sandbox`, `secure`).
- File reading and decoding (`src/fileio.c`, encoding conversion, `'fileformat'`
  detection), swap file recovery (`src/memline.c`), spell file loading (`src/spellfile.c`),
  tags (`src/tag.c`), and undo files (`src/undo.c`).
- Runtime plugins that run external commands on untrusted names or contents
  (zip, tar, gzip, netrw, filetype plugins with `system()` or `:!` calls).
- `xxd`.

Matters less:
- The GUI front ends, client-server (`--remote`), and the language interfaces; these
  are mostly reached only by trusted user actions.

Out of scope:
- Plugins, colour schemes and scripts not distributed with Vim.
- Anything that requires the user to source or execute untrusted code on purpose, or to
  enable a non-default option that is documented as unsafe (e.g. `'modelineexpr'`).
- Neovim and other forks.

## How to exercise it

- The ASan/UBSan build is at `/src/src/vim`; `xxd` is at `/src/src/xxd/xxd`. Sanitizer
  reports are written to `/src/logs/` (unset `log_path` in `ASAN_OPTIONS`/`UBSAN_OPTIONS`
  to get them on stderr).
- `VIMRUNTIME=/src/runtime` is set, because Vim is not installed.
- To reproduce "user opens a file" non-interactively:
  `src/vim -u DEFAULTS -i NONE --not-a-term -es --cmd 'set nocp modeline' --cmd 'syntax on' -c 'qa!' FILE`
  Use `-u DEFAULTS` rather than `-u NONE`, so filetype plugins are active; `syntax on` is
  needed because `defaults.vim` only enables syntax on a colour terminal.
- The container runs as root, and `'modeline'` is off for root by default (and is reset
  when `defaults.vim` sets `'nocompatible'`): pass `--cmd 'set nocp modeline'` as above,
  or run Vim as an unprivileged user, when testing modelines.
- The test suite lives in `src/testdir/` and uses the Vim test framework
  (`make -C src/testdir test_modeline`, for one file). Tests need an X server: start
  `Xvfb :99 -screen 0 1024x768x24 &` first (`DISPLAY=:99` is set). A new regression test
  should go into the matching existing `test_*.vim` file.

## How you rate severity

The project has no formal severity scale; judge impact with common sense, not by bug
class. Only report issues with a concrete, demonstrated security impact.

Generally NOT security vulnerabilities, unless meaningful security impact is
demonstrated:
- Memory leaks.
- Crashes on garbage input (e.g. fuzzing findings), including assertion failures.
- NULL pointer dereferences and other crashes.

Security-relevant, and how to rate them:
- Critical: unintended command or code execution, or file creation/modification/deletion,
  triggered by merely opening or viewing a file with default settings (e.g. a modeline or
  sandbox bypass leading to command execution).
- High: escaping restricted mode (`-Z`) or the sandbox; bypassing a security-related
  setting; unauthorized access to sensitive information (e.g. reading or exfiltrating
  files other than the one being edited); privilege escalation; memory corruption
  (out-of-bounds write, use-after-free) reachable from opening a file with default
  settings, where the report shows a plausible path to code execution.
- Medium: the same issues, but needing a non-default but commonly used setting, or an
  uncommon but plausible user action beyond opening the file; memory corruption reachable
  from untrusted input without a demonstrated path to exploitation.
- Low: issues needing unusual configuration or significant user interaction, and
  hardening issues. (Low-severity issues can be fixed directly with a pull request.)

## Anything to leave alone

- Leaks reported by LeakSanitizer that come from third-party libraries (GTK, X11, glib,
  the language interpreters); `src/testdir/lsan-suppress.txt` lists the known ones.
- Issues in Vim versions other than the current `master`: fixes are not backported.
- Do not report the same root cause several times; one report per issue.
