# Threat model

## What this project does and where untrusted input enters
Dreamwidth is a journaling and community site (a LiveJournal fork) in Perl, served by Plack/Starman with MySQL and Memcached. Assume every logged-in or anonymous user is an attacker. Untrusted input enters through:
- Web requests: controllers and routes in cgi-bin/DW/Controller, BML pages under htdocs, templates under views, and app.psgi.
- User HTML and CSS in entries, comments, profiles and journal styles, cleaned by cgi-bin/LJ/CleanHTML.pm, cgi-bin/HTMLCleaner.pm and cgi-bin/DW/CSSCleaner.pm (with the Rust cleaner in src/css-cleaner). doc/CLEANER-POLICY.md says what each surface may allow.
- User-written S2 journal styles (cgi-bin/LJ/S2*, src/s2), compiled and run on the server.
- Posting and reading protocols: XML-RPC and flat protocol (cgi-bin/LJ/Protocol.pm), the JSON API (api/, cgi-bin/DW/API), and post-by-email (cgi-bin/DW/EmailPost*, cgi-bin/DW/IncomingEmail.pm).
- Content the site fetches on a user's behalf: syndicated feeds, the LiveJournal importer (cgi-bin/DW/Importer), and the image and CSS proxies (src/proxy, /extcss).

## Components that matter most / least
- Most: anything that exposes locked, filtered or private entries and comments to people outside their access list; account takeover and session handling; stored XSS through the HTML, CSS or S2 paths; SQL injection; server-side request forgery from feeds, the importer or the proxies; code execution through S2.
- Less: admin-only tools that need site privileges, and development scripts under bin/dev.

## How to exercise it
- In the `tools/check` shell, the devcontainer postCreate hook is not run automatically. If the MySQL volume is empty, seed it from `/opt/dreamwidth-mysql` as in `.devcontainer/setup.sh`, start MySQL, and follow the database setup in `.github/workflows/ci.yml`. Start Memcached if a test needs it.
- Tests live in t/ and run with `prove`, for example `prove t/cleaner-*.t`, `prove t/privs.t t/media-security.t`, `prove t/auth-*.t`.

## How you rate severity
- Critical: remote code execution, or reading or changing another user's private content or account without interaction.
- High: stored XSS reachable by other users, SQL injection, SSRF reaching internal services, privacy bypass of locked or filtered content.
- Medium: reflected XSS, CSRF on state-changing actions, information leaks of non-public metadata.
- Low: issues that need site-admin privileges or unusual configuration.

## Anything to leave alone
- ext/dw-nonfree holds site-specific material under separate terms.
