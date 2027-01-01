# Threat model

## What this project does and where untrusted input enters

Hestia Control Panel (HestiaCP) is a hosting control panel for Debian and Ubuntu servers. One installation
manages web domains, mail, DNS zones, databases, cron jobs, backups and the firewall for many hosting
accounts on the same machine. It is installed on internet-facing servers and its backend runs as root.

Roles:

- **Unauthenticated internet user.** Reaches the panel's own web server (hestia-nginx with hestia-php,
  default port 8083): login, password reset, 2FA reset, the API endpoint, and static files.
- **Regular user (`user` role).** A hosting customer. May manage only their own domains, mail, databases,
  cron jobs, backups and files. Must never read or change another account's data, and must never gain
  root or `hestiaweb` privileges.
- **`dns-cluster` role.** An account used only for DNS synchronisation between servers.
- **Administrator (`admin` role).** Manages the whole server and is root-equivalent by design. An
  administrator running commands as root is not a vulnerability.

Where untrusted input enters:

- `web/` (PHP). Every form field, query parameter, cookie and header. The web interface runs as the
  unprivileged user `hestiaweb` and calls the CLI through `sudo /usr/local/hestia/bin/v-*`
  (`install/common/sudo/hestiaweb` allows every script in that directory). Arguments are expected to
  pass through `quoteshellarg()`.
- `web/api/index.php`. Two authentication modes: the legacy mode (user and password, or hash) and
  access keys with per-key command permissions (`install/common/api/`), both subject to
  `API_ALLOWED_IP`.
- `bin/v-*` and `func/*.sh` (Bash, run as root). Arguments arrive from the web interface, the API and
  the command line and are checked by the `is_*_format_valid` functions in `func/main.sh` and
  `func/domain.sh`.
- Service templates in `install/deb/templates/` and `install/common/templates/`. User-controlled values
  (domain names, aliases, document roots, mail accounts, DNS records) are written into nginx, Apache,
  PHP-FPM, Exim, Dovecot and BIND configuration.
- Backup and restore (`bin/v-backup-user`, `bin/v-restore-user`, `func/backup.sh`). A restore unpacks
  an archive that a regular user may have supplied or modified.
- Files and directories owned by a regular user under `/home/<user>/`. Root-owned scripts read, write,
  chown and delete inside these directories.
- Web terminal (`src/deb/web-terminal/`, Node.js with node-pty and WebSockets) and its session check
  (`web-terminal-session-auth.php`).
- The file manager integration (`install/deb/filemanager/`) and the phpMyAdmin single sign-on
  (`bin/v-add-sys-pma-sso`, `install/common/api/phpmyadmin-sso`).
- Remote servers for DNS clustering and remote backups (`func/remote.sh`).

## Components that matter most / least

Most important:

- Authentication and session handling in `web/login/`, `web/reset/`, `web/reset2fa/`, `web/inc/main.php`,
  including CSRF tokens and 2FA.
- Authorization: every place where the web interface or the API decides which user a command runs for.
  A regular user reaching another user's objects, or admin-only functions, is the core risk.
- The path from `web/` and `web/api/` into `bin/v-*`: shell-argument quoting, option injection into the
  programs the scripts call, and input validation in `func/`.
- Root scripts that operate on user-controlled paths (symlink and race conditions, path traversal),
  especially backup, restore, file operations, log handling and domain removal.
- Configuration templates, where a crafted value could inject directives into a root-owned service.
- The API access-key permission model.
- The web terminal.
- The jailed shell setup (`install/common/bubblewrap/`).

Less important, still in scope:

- `install/hst-install*.sh` and `install/upgrade/`. They run once as root with operator-supplied
  arguments. Report flaws that leave an installed system in an insecure state (permissions, default
  credentials, unsafe downloads).
- `src/` packaging and build scripts.

Out of scope:

- Anything under `test/`.
- Third-party software that Hestia installs or configures but does not develop (nginx, Apache, PHP, Exim,
  Dovecot, BIND, MariaDB, PostgreSQL, Roundcube, SnappyMail, phpMyAdmin, phpPgAdmin, FileGator) and
  libraries under `vendor/` or `node_modules/`. Report those upstream. Hestia's own configuration of
  them is in scope.
- `docs/` (the documentation site) and `workers/`.

## How to exercise it

- The image contains no running installation: there is no systemd, no `hestia.conf` and no user data.
  The checkout is at `/src` and is linked into `/usr/local/hestia/{bin,func,install,web}`, as the package
  installs it. `HESTIA=/usr/local/hestia` is set.
- PHP 8.5 with the extensions Hestia's own PHP build enables is at `/usr/local/hestia/php/bin/php`.
  Composer dependencies are installed in `web/inc/vendor` and `web/src/vendor`; front-end assets are
  built in `web/js/dist` and `web/css/themes`.
- The user `hestiaweb` exists with the project's sudo rule, so the privilege boundary between the web
  interface and the root CLI can be reproduced.
- Individual validation functions can be exercised by sourcing `func/main.sh` and the other files in
  `func/` in a shell. Many `bin/v-*` scripts need `$HESTIA/conf/hestia.conf` and `$HESTIA/data/`; create
  the minimum state a script needs, and say in the report what was created.
- `bats` and its helper libraries are installed. The suites in `test/*.bats` expect a full installation
  and do not run as they are; they show how the maintainers call the CLI and what a valid setup looks like.
- `shellcheck` is installed. `npm run docs:test` runs the documentation site's unit tests.

## How you rate severity

- **Critical:** remote code execution or authentication bypass without an account; any path from an
  unauthenticated user or a regular user to root or to an administrator session.
- **High:** a regular user reading or changing another account's data (files, mail, databases, DNS,
  backups, keys); command, SQL or configuration injection that needs a regular account; a regular user
  performing admin-only actions; stored XSS that executes in an administrator's session; privilege
  escalation from `hestiaweb` or from a jailed shell.
- **Medium:** CSRF on state-changing actions; reflected XSS; stored XSS that only reaches the same
  account; information disclosure about other accounts or the system; bypass of API key permissions
  within the key owner's own account; denial of service by a regular user against other accounts or
  the panel.
- **Low:** open redirects; password brute-forcing that circumvents rate limiting; weaknesses that need
  an administrator's cooperation.
- An administrator executing commands or reading files as root is intended behaviour, not a finding.
  Issues that only an administrator can trigger count only if they harm the administrator without their
  knowledge (for example stored XSS planted by a regular user).

## Anything to leave alone

Following the project's SECURITY.md, please do not report:

- theoretical attacks without a concrete, reproducible path;
- vulnerabilities in third-party libraries or services (report them upstream);
- social engineering, physical attacks, or attacks that need an already compromised device or network;
- weak SSL/TLS/SSH algorithms or protocols;
- reflected file download;
- self-inflicted attacks ("the user attacks themselves");
- anything in `/test/`.
