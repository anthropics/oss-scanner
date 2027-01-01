# Threat model: Ayakaleaf Pro

## What it is and where untrusted input enters

An open-source online LaTeX editor. Universities and research groups run it on their own servers, so students and
researchers can write papers and theses together in the browser. Users of an instance do not trust each other.

Untrusted input: HTTP requests to `web` (anonymous and logged in), real-time edits over Socket.IO, project content
(LaTeX, uploads, zips, linked URLs) compiled or converted in `clsi`, SSO responses (LDAP, SAML, OIDC), GitHub /
GitLab / Gitea / Dropbox / Zotero / Mendeley API data, git-bridge pushes, and MCP / AI assistant requests.

Internal services listen on 127.0.0.1 and trust each other; MongoDB and Redis are trusted.

## Components that matter most / least

Most (modules under `services/web/modules/`): `authentication`, `login-register`, `user-activate`, `user-emails`,
`oauth2-server`, `mcp-server`, `workbench`, `error-assistant`, `github-sync`, `gitlab-sync`, `gitea-sync`, `dropbox`,
`git-bridge`, `tpr-webmodule`, `admin-tools`, `template-gallery`, and compiles/conversions in `services/clsi`.

Least: `python-runner` (runs in the browser via Pyodide), `symbol-palette`, `learn`.

Out of scope: `develop/`, tests, `doc/`, `.github/`.

## How to exercise it

- The source is in `/src`, with the Node.js dependencies installed. MongoDB, Redis and TeX Live are not, and the Java Git
  server in `services/git-bridge` is not built.
- Unit tests of `web`, without those that cannot pass here:
  `cd /src/services/web && yarn run test:unit:parallel $(find test/unit modules/*/test/unit -name '*.test.mjs' | grep -vE 'Settings/|Subscription/|UserAuditLogHandler')`
- Unit tests of `clsi`, `docstore`, `document-updater`, `filestore`, `notifications`, `project-history` and `real-time`:
  `yarn run test:unit` in the folder of the service.

## How you rate severity

- **Critical**: unauthenticated RCE; auth bypass or account takeover; compile/conversion escaping its project.
- **High**: access to other users' projects without permission; privilege escalation to admin; theft of stored
  third-party tokens; SSRF to internal services; stored XSS.
- **Medium**: reflected XSS, CSRF, info leaks (emails, project names), open redirects, unauthenticated DoS.
- **Low**: admin-only issues, self-XSS, missing headers, authenticated DoS.
