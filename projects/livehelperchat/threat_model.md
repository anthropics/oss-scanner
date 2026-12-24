# Threat model: Live Helper Chat

## What this project does and where untrusted input enters

Live Helper Chat is an open-source PHP live support, ticketing/mail-conversation, chatbot, and customer-engagement web application. This enrollment covers the core repository `LiveHelperChat/livehelperchat` (`master` branch): everything under `lhc_web/`, including controllers (`lhc_web/modules/lh*/`), core business logic (`lhc_web/lib/core/`), models (`lhc_web/lib/models/`, `lhc_web/lib/vendor_lhc/LiveHelperChat/Models/`), templates and frontend assets (`lhc_web/design/defaulttheme/`), and CLI/cron entrypoints (`lhc_web/cron.php`).

The container also installs the two official companion extensions used in standard deployments — `lhcphpresque` (`lhc_web/extension/lhcphpresque/`) and `nodejshelper` (`lhc_web/extension/nodejshelper/` plus the Go WebSocket server `/usr/local/bin/lhcnodejs` built from `NodeJS-Helper/nodejshelper/serversc/go-server`) — so the full production stack runs locally. Reports and patches should target Live Helper Chat core in `/src`; if a finding originates inside a companion extension repository rather than core, state that clearly.

Untrusted input enters through:

- **Anonymous visitor chat & widget endpoints:** public routes under `lhc_web/modules/lhchat/` (`start`, `startchat`, `chatwidget`, `addmsguser`, `syncuser`, `readoperatormessage`, `voteaction`, `sendchat`, etc.) and the Widget REST API (`lhc_web/modules/lhwidgetrestapi/`). Visitors control nicknames, emails, phone numbers, chat messages (including BBCode), custom variables, referrers, user-agent strings, and chat-start form fields.
- **Public file upload & download endpoints:** `lhc_web/modules/lhfile/` (`uploadfile.php`, `uploadfileonline.php`, `storescreenshot.php`, `downloadfile.php`, `verifyaccess.php`).
- **Other public visitor modules:** forms (`lhform`), surveys (`lhsurvey`), captcha (`lhcaptcha`), paid chat (`lhpaidchat`), Jitsi/voice-video (`lhjitsi`, `lhvoicevideo`), push notifications (`lhnotifications`), and mail tracking pixels (`lhmailconv/tpx`).
- **Authentication & session endpoints:** `lhc_web/modules/lhuser/` (`login.php`, `forgotpassword.php`, `remindpassword.php`, `autologin.php`, remember-me cookies `lhc_rm_u`, WebAuthn/2FA).
- **Inbound webhooks and emails:** `lhc_web/modules/lhwebhooks/` and inbound email messages/attachments ingested by `lhc_web/modules/lhmailconv/` (HTML email bodies, headers, and attachments later viewed by operators in the back-office).
- **Back-office (`/site_admin/`) routes:** operator and department-scoped screens across `lhchat`, `lhmailconv`, `lhfile`, `lhcannedmsg`, `lhgroupchat`, `lhviews`, `lhexport`, `lhstatistic`, `lhuser`, `lhtheme`, `lhgenericbot`, and `lhdepartment`.
- **Authenticated APIs:** Admin/operator REST API (`lhc_web/modules/lhrestapi/`, HTTP Basic `username:api_key`), AI MCP server (`lhc_web/modules/lhaimcp/`), mobile/XML/XMPP modules (`lhmobile`, `lhxml`, `lhxmp`).
- **Real-time WebSocket traffic:** `/socketcluster/` proxied by Nginx to `lhcnodejs` (authenticated with tokens signed using `site.secrethash`).
- **Remote servers & integrations:** responses fetched by bot REST API actions (`lib/core/lhgenericbot/actionTypes/lhgenericbotactionrestapi.php`), outgoing webhooks (`lhwebhooks`), translation/speech providers, and IMAP/SMTP servers (`lhmailconv`).

### Actors

Severity depends first on who the attacker is and whether they need an admin-created account. Live Helper Chat has **no public operator self-registration**; every back-office account is created by an Administrator.

| Actor | How they get access | Trust |
|---|---|---|
| Anonymous visitor | None needed | Untrusted. High band. May interact only with public widget/form/survey/login endpoints. |
| Visitor with an active chat (`chat_id` + `hash`) | Starts a chat through the public widget | Untrusted. High band. May access only their own chat and its files/survey. Reading or modifying any other visitor's chat, or reaching operator functionality, crosses a boundary. |
| Standard Operator (`Operators` group) | Admin-created, assigned to specific department(s) | Partly trusted. Low/Medium band (High/Critical for RCE or admin privilege escalation). Holds day-to-day chat/mail/file permissions for assigned departments only. Must not bypass RBAC (`hasAccessTo`), access unassigned departments, bypass CSRF, escalate to Administrator, or reach RCE/SQLi. |
| Restricted Operator / REST API key user | Admin-created with limited role functions, department scope, or API key IP restrictions | Partly trusted. Crossing assigned role, department, or IP restrictions is in scope. |
| Administrator (`Administrators` group, `* / *`) | Admin-created | Fully trusted. Can configure settings, users/roles, themes (including custom HTML/CSS/JS), webhooks, bot REST APIs, and upload rules. Not rated except when bypassing explicit deployment hardening (see below). |

**Hardening settings.** In `lhc_web/settings/settings.ini.php`:
- `site.rest_api_limit.deny_local` is `true` by default to stop outbound bot/REST requests from reaching loopback/internal hosts. Bypassing this protection (e.g., via redirect, DNS/IP encoding, or IPv6 representation) is in scope.
- `site.trusted_host_patterns`, `site.one_login_per_account`, and `site.disable_rest_api_by_user` are optional hardening controls; bypasses of an enabled hardening control are in scope (state that the finding depends on that setting).

**Translations are trusted**, like code. A finding that requires a malicious translation file in `lhc_web/translations/` is out of scope.

## Components that matter most / least

Most important:

- **Authorization, RBAC, and department isolation:** `erLhcoreClassUser::hasAccessTo($module, $functions)` (`lhc_web/lib/core/lhuser/lhuser.php`), `erLhcoreClassChat::hasAccessToRead()` / `hasAccessToWrite()` / `getDepartmentLimitation()` (`lhc_web/lib/core/lhchat/lhchat.php`), `erLhcoreClassUserDep` (`lhc_web/lib/core/lhuser/lhuserdep.php`), and visitor chat `hash` checks.
- **Secondary & twin endpoints:** An authorization or department check enforced on the primary `/site_admin/` view is often missing on its AJAX, JSON, export (`lhexport`), archive (`lhchatarchive`), REST API (`lhrestapi`), MCP (`lhaimcp`), or file download (`lhfile/downloadfile.php`) twin. Check each path independently.
- **SQL injection:** `erLhcoreClassDBTrait` (`lhc_web/lib/core/lhcore/lhdbtrait.php`) binds standard `filter`/`filterlike` values, but raw parameters (`customfilter`, `filter_custom`, `sort`, `group`, `having`, `select_columns`, `leftjoinraw`, `filtergtenbind`/`filterltenbind`) and direct `ezcDbInstance::get()->query()` calls are common injection sinks if user input reaches them unvalidated.
- **XSS and content sanitization:** Visitor input (chat messages, nicknames, emails, custom fields, referrers, uploaded filenames) and inbound email HTML (`lhmailconv`) rendered into the operator dashboard (`lhc_web/design/defaulttheme/tpl/` and React/Svelte UI components) or visitor widget. Pay special attention to `erLhcoreClassBBCode` / `erLhcoreClassBBCodePlain`, HTML/SVG sanitization (`enshrined/svg-sanitize`), and unescaped `echo` / `dangerouslySetInnerHTML` / `{@html ...}` sinks.
- **File upload, download, and path traversal:** `lhc_web/modules/lhfile/` (`uploadfile.php`, `uploadfileonline.php`, `uploadfileadmin.php`, `downloadfile.php`, `storescreenshot.php`, `attatchfilemail.php`), extension/MIME validation, active content (HTML/SVG/PHP) handling, and access control on stored files under `lhc_web/var/storage*`.
- **Authentication, sessions, CSRF, and tokens:** `lhuser` login, remember-me (`lhc_rm_u`), password reset (`forgotpassword`/`remindpassword`), autologin hashes, REST API key validation (`lib/core/lhrestapi/`), MCP keys (`lhaimcp`), WebSocket token signing (`site.secrethash`), and CSRF checks (`erLhcoreClassUser::instance()->validateCSFRToken()`).
- **SSRF in bots, webhooks, and integrations:** `lib/core/lhgenericbot/actionTypes/lhgenericbotactionrestapi.php`, `lhwebhooks`, and `lhmailconv` outbound fetches, especially bypasses of `rest_api_limit.deny_local`.
- **Deserialization and code/template execution:** `unserialize()` on user- or operator-influenced data, template compilation in `lhc_web/cache/compiledtemplates/`, and any shell/command invocations.

Out of scope:

- Third-party libraries in `lhc_web/lib/vendor/`, `lhc_web/ezcomponents/`, `lhc_web/lib/vendor_lhc/Pachico/`, and `lhc_web/lib/vendor_lhc/enshrined/`, except where Live Helper Chat's own usage creates the vulnerability.
- `lhc_web/modules/lhinstall/` (the web installer is blocked once `'installed' => true` in `settings/settings.ini.php`), `lhc_web/cli/`, `lhc_web/doc/`, `lhc_web/translations/`, and build/deploy scripts (`deploy.sh`, `gulpfile.js`, `webpack.config.js`).
- Vulnerabilities strictly inside the separately maintained companion repositories (`lhcphpresque` or `NodeJS-Helper`) with no bug in `LiveHelperChat/livehelperchat`.

## How to exercise it

- Run `lhc-start` first. It starts MariaDB, Redis, PHP-FPM 8.5, the Go WebSocket server (`lhcnodejs` on `127.0.0.1:8000`), `php-resque` workers, and Nginx (`http://127.0.0.1/`). It is safe to run again. `lhc-stop` stops all services.
- Seeded accounts (password equals username):
  - `admin` / `admin` — `Administrators` group (full `* / *` role)
  - `operator` / `operator` — `Operators` group, assigned to the `Support` department (`dep_id = 1`)
  - Anonymous visitor — no login (`http://127.0.0.1/`, `http://127.0.0.1/widgetrestapi/...`)
- Database: MariaDB on `127.0.0.1:3306`, database `lhc`, user `lhc`, password `lhc`.
- Redis: `127.0.0.1:6379` (db 0 holds PHP sessions and the Go WebSocket pub/sub bus; db 1 holds `php-resque` queues).
- Outgoing emails are captured to `/var/mail/lhc/*.eml` (via `/usr/sbin/sendmail`), so password-reset links and notifications can be inspected offline.
- Runtime logs: `/var/log/nginx/error.log`, `/var/log/php-fpm-error.log`, `/var/log/php-error.log`, `/var/log/lhcnodejs.log`, and `/src/lhc_web/cache/resque.log`.
- Nginx + PHP-FPM serve `/src/lhc_web` directly with `opcache.revalidate_freq = 0`, so PHP edits in `/src/lhc_web` take effect on the next request. If you edit templates under `design/`, clear compiled templates (`rm -rf /src/lhc_web/cache/compiledtemplates/*` or `cd /src/lhc_web && setpriv --reuid=www-data --regid=www-data --init-groups php cron.php -s site_admin -c cron/util/clear_cache`).
- Cron jobs can be exercised directly as `www-data`, for example:
  `cd /src/lhc_web && setpriv --reuid=www-data --regid=www-data --init-groups php cron.php -s site_admin -c cron/workflow`
- Live Helper Chat does not ship an automated PHPUnit test suite in this repository; verify vulnerabilities and fixes with self-contained `curl` / PHP reproducers against the live local instance at `http://127.0.0.1/`.

### Reproducers must not fabricate the attacker's state

Set up only what a legitimate administrator would: create users/roles/departments, enable a documented feature or REST API key, or start a chat as a visitor. Then drive the attack **as the claimed actor** through the normal HTTP, WebSocket, or REST API interface. Do not forge a CSRF token from an admin session, modify `settings.ini.php` or the database to grant the attacker permissions they do not have, or run the exploit from an administrator's cookie. Reading the database or `/var/mail/lhc/` to verify the outcome is fine. If the attack only works via such a shortcut, it is not a finding.

For XSS, demonstrate that the payload executes in an unescaped HTML/JS context (not merely that the string appears HTML-encoded inside an attribute or JSON field).

## How you rate severity

Two questions settle the band, in this order:

1. **Who is the attacker?** Anonymous visitors (including visitors who start a chat through the public widget) are in the high band. Admin-created Operators and API-key users are in the authenticated-operator band. Actions an Administrator can already perform by design are not rated unless they bypass a hardening setting.
2. **Is the exploit chain real and unconditional?** Unchained, default-config issues earn the top of a band. **XSS that leads to RCE (via an Administrator's session) is still rated as XSS** unless a separate server-side bug is chained.

### Anonymous visitor (unauthenticated, or visitor with own chat hash)

| Finding | Severity |
|---|---|
| Proven RCE, unchained, no preconditions | Critical |
| Pre-auth SQL injection or authentication bypass to Administrator | Critical |
| Authentication bypass to Operator, or arbitrary file read/write | High |
| Stored XSS firing in an Operator or Administrator browser (e.g., via chat message, visitor field, or inbound email) | High |
| Reading or modifying another visitor's private chats, messages, or uploaded files (IDOR / hash bypass) | High |
| SSRF able to read responses from internal/loopback services | High |
| Reflected XSS, or Stored XSS affecting only visitors | Medium |
| CSRF against an Operator/Administrator with demonstrated state-changing impact | Medium |
| Blind SSRF that cannot read responses | Low |
| Other low-impact information disclosure or minor issues | Low |
| No real security impact | Informative |

### Authenticated Operator (admin-created, non-Administrator)

| Finding | Severity |
|---|---|
| Proven RCE, unchained | High |
| Privilege escalation from Operator to Administrator | High |
| SQL injection | High |
| Stored XSS firing in an Administrator's browser | Medium |
| Cross-department IDOR (reading/modifying chats, mails, or files in unassigned departments) or RBAC bypass | Medium |
| Bypass of `rest_api_limit.deny_local` SSRF protection (reading internal responses) | Medium |
| Other authorization or input-handling issues with limited impact | Low |
| No real security impact | Informative |

### Rules by class

- **Validity comes before severity.** Every finding must name the actor, what they already hold through the normal interface, and the specific capability or data they gain. No gain means no finding, however untidy the code looks.
- **SQL injection:** Must show real SQL syntax control reaching MariaDB (not a rejected filter or strictly cast `(int)` parameter).
- **Deserialization:** Phar deserialization through file-stat wrappers is not exploitable on PHP 8+. Object injection via `unserialize()` requires a real, reachable gadget chain in installed code; without one, rate as Informative.
- **SSRF:** Needs proof that an internal/loopback service returned distinct data (or bypassed `rest_api_limit.deny_local`). Blind requests to public URLs configured by an Administrator are by design.
- **CSRF:** Must work cross-origin under default `SameSite=Lax` session cookies and lack a valid `validateCSFRToken()` check on a state-changing action that gives an attacker real impact.
- **IDOR:** Valid only when crossing a real boundary (visitor-to-visitor, unassigned department, or unauthorized role).
- **Open redirects, sanitizer bypasses without a sink, and theoretical race conditions** without demonstrated security impact are Informative.

## How reports and patches should look

- State the claim in one sentence: *\<actor\> can \<action\> against \<target\>, which they otherwise could not.*
- Include an explicit **actor / already holds / gains** line, whether a default install is affected or which non-default setting is required, and the severity from the tables above.
- Summarize impact in plain language (who can do it, what account they need, what they get) before technical details.
- Name the exact affected file(s) and function(s), and include a self-contained reproducer (`curl` / PHP CLI script) that runs offline against `http://127.0.0.1/` after `lhc-start`.
- Provide patches as `git diff` against `/src`. Use Live Helper Chat's existing primitives — `erLhcoreClassUser::instance()->hasAccessTo()`, `validateCSFRToken()`, `erLhcoreClassChat::hasAccessToRead()`/`hasAccessToWrite()`, `erLhcoreClassChat::getDepartmentLimitation()`, `erLhcoreClassDBTrait` bound filters or PDO `bindValue()`, and `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` — and check sibling endpoints (`lhrestapi`, `lhexport`, `lhchatarchive`, `lhwidgetrestapi`) for the same defect.

## Anything to leave alone

- Anything an Administrator (`* / *`) can already do by design, including configuring custom HTML/CSS/JS in themes or widgets, setting webhook/bot URLs, managing users/roles, or configuring upload extensions — unless it bypasses an explicit hardening control (`rest_api_limit.deny_local`, `trusted_host_patterns`).
- `lhc_web/modules/lhinstall/` when the application is already installed (`'installed' => true`).
- Username or email enumeration on login or password reset without further impact.
- Version disclosure (`doc/CHANGELOG.txt`), full path disclosure from PHP notices/warnings, missing HTTP security headers, and missing rate limiting on login or public endpoints.
- Self-XSS and login/logout CSRF.
- Brute force, denial of service, resource/memory exhaustion, spam, phishing, and social engineering.
- Clickjacking with minimal security impact and mixed-content warnings on passive assets.
- Findings that require `debug_output => true`, `display_errors = On`, an already-compromised host, or a broken web-server configuration (e.g., serving `/settings/settings.ini.php` directly).
- Theoretical issues with no demonstrated security impact against the running application.
