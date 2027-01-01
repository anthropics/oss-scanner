# Threat model

## What this project does and where untrusted input enters
NPMplus is a reverse proxy with a web UI, based on nginx-proxy-manager. A Node.js backend (Express, in `backend/`) stores hosts, certificates, access lists and users in a database and renders nginx configuration from Liquid templates (`backend/templates/`). nginx (built from source with aws-lc and the patches in `patches/`) serves the proxied traffic and the web UI.

Untrusted input enters through:
- all traffic that nginx proxies on 80/443 (tcp and udp), including streams, access lists, basic auth, mTLS and the CrowdSec bouncer
- the web UI and API on port 81, before login (login, OIDC callback, MFA, rate limits) and after login as a non-admin user
- everything a logged-in non-admin user can submit: domain names, forward hosts, locations, access list entries, uploaded certificates and keys, DNS provider credentials
- responses from upstream servers, ACME servers and OIDC providers

## Trust boundaries
- Admin users (`npmplus_is_admin`) are nearly fully trusted. They can set raw nginx configuration (`advanced_config`, `npmplus_location_config`, `npmplus_advanced_config`) and regex domains.
- Non-admin users are not trusted. They must only see and change what their permissions (`visibility`, `<type>:view`, `<type>:manage`) allow. Any way for a non-admin user to get text into the nginx config outside of what `assertNginxValue` and `nginxQuote` in `backend/lib/utils.js` allow, to run commands, to read or write files, or to reach other users' data is in scope.
- Clients of the proxied hosts are not trusted at all.

## Components that matter most
- Most: the backend (`backend/`), the templates and their escaping, the authentication and session code, and the nginx configuration in `rootfs/usr/local/nginx/conf/`.
- Also in scope: the shell scripts in `rootfs/usr/local/bin/`, the frontend (`frontend/`, for XSS and CSRF) and the patches in `patches/`.

## How to exercise it
- The image is the production image built from `Dockerfile`. The checkout is in `/src`, the installed backend in `/app` and the built frontend in `/app/frontend`.
- `entrypoint.sh` starts the whole stack (nginx, backend, goaccess) with dinit. Data lives in `/data`.

## How you rate severity
- Critical: unauthenticated code execution, or an unauthenticated login bypass.
- High: code execution (excluding admins via custom/advanced nginx config), nginx config injection, file read or write, or privilege escalation by a logged-in non-admin user; a bypass of an access list, basic auth or mTLS on a proxied host.
- Medium: access to other users' data within the permission model, stored XSS, CSRF, a DoS that a single unauthenticated request can cause.
- Low: missing hardening, information leaks without direct impact.

## Anything to leave alone
- Do not report that admins can run arbitrary code through the custom nginx configuration fields; this is intended. Any way for a non-admin user to set or influence these fields is in scope.
