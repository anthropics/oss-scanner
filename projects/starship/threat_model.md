# Threat model

## What this project does and where untrusted input enters
Starship is a cross-shell prompt written in Rust (`starship prompt`, `starship module`, `starship init <shell>`, `starship statusline`). Once installed in a user's shell, it runs automatically on every prompt redraw.

The primary security boundary is a user `cd`-ing into an **untrusted directory or repository** (such as a newly cloned repository or a directory owned by another user on a shared multi-user system).

**Important trust boundary (`gix` convention):** Starship follows `gix` (gitoxide) repository trust conventions (`gix::sec::Trust::Full` vs `Reduced`, i.e., owned by the current user or explicitly marked safe via `safe.directory`). For now, **we concede that code/commands configured by Git may execute inside a trusted Git repository** (per `gix` trust rules, e.g., `.git/config`, filters, `fsmonitor`, or invoked `git` subprocesses in a `Trust::Full` repo). However:
- In an **untrusted** Git repository (`gix::sec::Trust::Reduced`, e.g., owned by another user and not in `safe.directory`), Starship must **not** bypass ownership/trust checks or execute repository-controlled commands or config.
- Even when inside a `gix`-trusted repository (such as a freshly cloned repo owned by the current user), **untrusted data** (branch names, file/directory names, manifest files, symlinks, command output) must not cause shell command injection via Starship's init scripts/prompt quoting, argument injection into external tools, terminal escape injection, or unbounded-resource DoS.

Untrusted inputs include:
- Directory names, file names, symlinks, and special files (e.g., FIFOs, `/dev/zero`) in the current working directory and ancestor directories.
- Repository metadata and project manifest files parsed by modules (`.git/*`, `.hg/*`, `package.json`, `Cargo.toml`, `pyproject.toml`, XML/JSON/JSONC/TOML/YAML/INI, version files, etc.).
- VCS metadata such as branch names, tags, commit subjects, stash entries, and paths containing shell metacharacters, newlines, or terminal escape sequences (ANSI/CSI/OSC).
- Output produced by external tools invoked by modules (`git`, `hg`, language runtimes, custom commands).
- CLI arguments passed from shell hooks (`--path`, `--logical-path`, `--status`, `--cmd-duration`, etc.) and stdin JSON passed to `starship statusline claude-code`.

The user's own `starship.toml` configuration file and process environment variables are treated as **trusted**, except where Starship unsafely interpolates untrusted directory/VCS/command data into user-configured formats or shell integration code.

## Components that matter most / least
**Highest priority:**
- `src/init/` — Shell integration scripts (`bash`, `zsh`, `fish`, `powershell`, `elvish`, `nushell`, `tcsh`, `xonsh`, `ion`, `cmd`) and binary-path / prompt-output quoting where escaping bugs can cause shell command injection (see historical CVE-2024-41815).
- `src/utils.rs` and `src/modules/custom.rs` — External command execution (`exec_cmd`, `create_command`), binary lookup, timeout enforcement, and safe file reading (`read_file`, symlink / special-file handling; see historical GHSA-x486-6jjc-phfp).
- `src/modules/git_*.rs`, `src/modules/hg_branch.rs`, `src/modules/fossil_*.rs`, `src/modules/pijul_channel.rs`, `src/modules/vcsh.rs` — VCS inspection via `gix` and external VCS binaries, including preserving Git repository ownership (`safe.directory`) protections (see historical GHSA-679r-jwc5-r5m3) and safely handling untrusted ref/branch names.
- `src/modules/` — File- and manifest-parsing modules handling untrusted files in the working tree (memory exhaustion, panics, infinite loops, stack overflows, ReDoS).
- `src/print.rs`, `src/formatter/`, `src/segment.rs` — Prompt formatting, shell prompt wrapping (`\[...\]`, `%{...%}`), and terminal escape sequence handling.
- `src/context/` — Directory scanning, ancestor traversal, and symlink handling.

**Lower priority / out of scope:**
- `docs/`, `media/`, and `install/` (documentation, assets, packaging scripts).
- Non-prompt utilities (`starship preset`, `starship completions`, `starship bug-report`, `starship config-schema`) unless they contain a clear security bug.
- Purely visual/cosmetic prompt alignment bugs without security impact.

## How to exercise it
- The debug binary is at `/src/target/debug/starship`.
- Run the test suite offline:
  - `cargo test --locked --workspace --all-features`
  - `cargo test --locked --workspace --all-features -- --include-ignored` (includes `git` and `hg` integration tests)
- Exercise prompt and module rendering directly against crafted untrusted directories:
  - `/src/target/debug/starship prompt --path /tmp/test-dir`
  - `/src/target/debug/starship module <module_name> --path /tmp/test-dir`
- Exercise shell init scripts offline using `bash`, `zsh`, or `fish` with `/src/target/debug/starship init <shell> --print-full-init`.

## How we rate severity
- **Critical**: Arbitrary command execution (shell injection / RCE) triggered simply by `cd`-ing into an untrusted directory or repository under the default configuration (or via default shell init hooks).
- **High**: Arbitrary command execution requiring a non-default but realistic configuration (e.g., `custom` modules or opt-in modules) or a multi-user shared repository ownership bypass (such as bypassing Git's `safe.directory` check); arbitrary file overwrite or local secret/credential exfiltration; memory corruption / `unsafe` UB leading to code execution.
- **Medium**: Terminal escape sequence injection (attacker-controlled OSC/CSI sequences from untrusted repo/branch/file names emitted raw to the terminal); reliable DoS (unbounded memory allocation, crash/panic, or hang bypassing `scan_timeout`/`command_timeout`) triggered by an untrusted directory, symlink, FIFO, or malformed file.
- **Low**: Minor local information disclosure in prompt output, DoS or crashes requiring attacker control over `starship.toml`, or low-impact bugs in non-prompt subcommands (`explain`, `timings`, `preset`).

## Anything to leave alone
- **Execution inside `gix`-trusted Git repositories**: For now, we concede that Starship may execute Git or repository-configured commands/hooks/filters/config inside a Git repository that `gix` considers trusted (`gix::sec::Trust::Full`, i.e., owned by the current user or explicitly listed in `safe.directory`). Do not report findings whose exploit requires modifying `.git/config` (or equivalent Git execution hooks) inside a repository already trusted by `gix`.
- **Trusted configuration and environment**: Findings that require the attacker to already control the user's `starship.toml`, process environment variables, or shell rc files (for example, `custom.<name>.command` intentionally executes user-configured commands, and environment variables such as `STARSHIP_CONFIG` are trusted).
- Normal invocation of user-installed tools (`git`, `node`, `python`, etc.) on `PATH`, unless Starship passes untrusted data unsafely (argument/flag injection) or bypasses the tool's own untrusted-directory protections (like Git `safe.directory` in a `gix::sec::Trust::Reduced` repo).
- Benign slowness bounded by `scan_timeout` / `command_timeout`, or test failures caused solely by external tools not installed in the offline scan container.
