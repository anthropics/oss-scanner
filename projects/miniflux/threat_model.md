# Threat model: Miniflux

Miniflux is a self-hosted, multi-user feed reader written in Go, with a PostgreSQL database. It downloads feeds and web pages, sanitizes the HTML, and serves it through a web UI and three APIs. Instances are often reachable from the Internet.

**Read the "Out of Scope" section of `/src/SECURITY.md` first. It applies in full.**

## Untrusted input

- Feeds, article pages, icons and redirects from remote servers: `internal/reader`
- Media relayed by the media proxy: `internal/ui/proxy.go`
- HTTP requests: `internal/ui`, `internal/api`, `internal/fever`, `internal/googlereader`
- OPML imports, and the filter, rewrite and scraper rules set by users
- Responses from integrations (`internal/integration`) and OAuth2 providers (`internal/oauth2`)

Attackers: an anonymous visitor, the author of a feed or linked page, and a logged-in user who is not an administrator. The administrator, the host, the database and the configuration are trusted.

## What matters most

1. Authentication, sessions and CSRF protection.
2. Separation between users: no access to the data, settings or credentials of another user.
3. The private network filter: `internal/urllib/url.go`, `internal/reader/fetcher/request_builder.go`, `internal/http/client/client.go`.
4. The HTML sanitizer (`internal/reader/sanitizer`) and the Content-Security-Policy (`internal/ui/view`): feed content must not run scripts on the Miniflux origin.
5. Feed cookies and passwords: only sent to the website of the feed.
6. Availability: a panic during a background refresh (`internal/worker`) stops the whole process.

## How to exercise it

Run `start-postgres` first.

- `make test` runs the unit tests, and `make integration-test` tests the storage layer and the APIs.
- `make run` listens on `http://127.0.0.1:8080`, with the administrator `admin` / `test123`. To add a regular user:
  `curl -u admin:test123 -H 'Content-Type: application/json' -d '{"username":"alice","password":"test123"}' http://127.0.0.1:8080/v1/users`
- `go test -run '^$' -fuzz FuzzSanitizer -fuzztime 60s ./internal/reader/sanitizer` runs a fuzz test. Others are in `parser`, `rewrite`, `encoding`, `date` and `xml`. `FuzzSanitizer` can fail on harmless output, such as a tag left open at the end of the input.

Private addresses are refused by default. To use a feed or an integration on `127.0.0.1`, set `FETCHER_ALLOW_PRIVATE_NETWORKS=1` or `INTEGRATION_ALLOW_PRIVATE_NETWORKS=1`. Leave both unset to test the filter.

## Severity

Name every option the attack needs. Documented features that are off by default, such as OAuth2, `CERT_DOMAIN` or `DISABLE_LOCAL_AUTH`, do not lower the rating. A rare proxy or network setup does.

- **Critical:** code execution on the server, or access to any account without logging in.
- **High:** denial of service by an anonymous visitor with few requests. A user who becomes administrator, or reads the private data of another user.
- **Medium:**
  - A user or a feed author who crashes the server or exhausts its memory.
  - A user who reads responses from internal services (SSRF).
  - Stored XSS that runs despite the Content-Security-Policy.
  - Feed cookies or passwords sent to another website.
  - Limited changes to the data of another user.
  - Limited access to one account without its credentials, such as its feeds and articles only.
- **Low:** open redirects, secrets exposed only to someone who can read the database, SSRF that needs a rare setup, and HTML injection blocked by the Content-Security-Policy.

## Not vulnerabilities

- Custom CSS and JavaScript that only run for the user who set them.
- What an administrator can do to other users.
- Anything that needs `FETCHER_ALLOW_PRIVATE_NETWORKS`, `FETCHER_ALLOW_PRIVATE_FEED_PROXY` or `INTEGRATION_ALLOW_PRIVATE_NETWORKS`.
- Issues in `contrib/`, `packaging/`, `.devcontainer/`, `.github/` or test code, including default credentials.
- Issues in the [published advisories](https://github.com/miniflux/v2/security/advisories), which are fixed. Bypassing a fix is in scope.
