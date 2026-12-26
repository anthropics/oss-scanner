# Threat model — Link (PawLink)

## 1. What the project is and where untrusted input enters

Link (branded PawLink / 宠伴 in the client) is a local social and pet-community app made of:

- `server/` — a Go/Gin HTTP API with JWT authentication, WebSocket realtime messaging, MySQL (GORM) storage, MinIO object storage for uploaded media, and an optional Redis for rate limiting and caches. This is the main attack surface.
- `frontend/` — a Flutter mobile client (Dart). It talks to the API, renders user-generated content, handles deep links, QR ("paw code") scanning, and uploads photos/videos.
- `frontend/rust/link_core/` — a small Rust library (`flutter_rust_bridge`) linked into the client that decodes, rotates (EXIF), resizes (long side 1600), flattens transparency and re-encodes untrusted user photos to JPEG before upload (`prepare_one`, `normalize` in `src/api.rs`).

Every user-registered account is untrusted, and so is every byte that arrives over HTTP, WebSocket, or inside an uploaded image/video.

### Trust boundaries and entry points

- **Unauthenticated network boundary** — `GET /health`, `GET /readyz`; `GET /api/v1/regions`; `POST /api/v1/auth/register`, `/auth/login`, `/auth/wechat`; `POST /api/v1/admin/login`; `GET /p/:code` and `POST /p/:code/finder` (public pet-collars landing page, the only anonymous page for strangers); `GET /u/:id` (public user card); `GET /api/v1/videos/:id/stream` (uses short-lived signed query parameters because mobile video players cannot send an Authorization header); `GET /api/v1/ws` (WebSocket, token in query string). Rate limiting on the sensitive ones depends on Redis; confirm it fails closed where it matters.
- **Authenticated user boundary** — everything else under `/api/v1` behind `middleware.AuthWithValidator` (JWT plus a session-version check so password change / account deletion revokes older tokens). This includes posts, videos, listings/second-hand goods, deals and disputes, help requests, events, pets, conversations/messages, notifications, settings, search/recommendations, invites/credits/growth, map content and user-created place marks. Every handler that takes an `:id` is an authorization checkpoint (IDOR is the most likely class of bug here).
- **Upload boundary** — `POST /api/v1/uploads` (images, per-kind size limits, MIME detection in `internal/storage`, extension normalisation) and `POST /api/v1/uploads/video` (MP4/WebM). Untrusted media is later served back from MinIO (directly or through the deployment's Caddy `/media` proxy). Look for content-type confusion, SVG/HTML upload, path/key traversal, overwriting another user's objects, and oversized or malformed inputs.
- **Admin boundary** — `/api/v1/admin/*` behind `AdminAuth` and per-route `RequirePermission(...)`. Role-permission grants must be enforced server-side for every endpoint, including the generic `DELETE /admin/:type/:id` dispatch.
- **Public web pages** — `GET /p/:code` and `GET /u/:id` render user-influenced fields (pet name, nickname, city, notes, etc.) as HTML for anonymous visitors; stored HTML/script injection there is high impact. Public identifiers must not leak phone numbers, precise addresses, or private media.
- **Outbound integrations** — WeChat login exchange, AMap (高德) geocoding / POI / reverse-geocoding web services, and the AI chat feature (`/api/v1/ai/chat`). SSRF or leaking secrets/keys through these paths matters.
- **Client boundary** — the Flutter app trusts the API; deep links, share intents, QR codes and content returned by the server are untrusted input to the client. The Rust photo pipeline parses arbitrary attacker-supplied image files on the user's device.

## 2. Components that matter most / least

Most important:

1. `server/internal/handler/` — auth (`auth.go`, WeChat, password reset), admin and its permission checks, uploads and media handlers, video stream signing, conversations/messages, deals/disputes/credits, public landing pages (`public_pet.go`, `public_user.go`), WebSocket auth (`ws.go`), rate limited endpoints.
2. `server/internal/middleware/` — JWT validation + session-version validation, admin auth, Redis rate limiter behaviour.
3. `server/internal/router/router.go` — route table and which routes are public vs secured vs admin-only.
4. `server/internal/storage/` — MIME sniffing, object key construction, old-media cleanup, public URL construction.
5. `server/internal/ws/` — WebSocket origin/auth and message routing between users.
6. `frontend/rust/link_core/src/api.rs` — hand-written image processing of untrusted files (EXIF parsing, resize, JPEG re-encode).
7. `frontend/lib/src/api/`, `lib/src/services/` (deep links, share intents, realtime, location) — where server data and external intents enter the client.

Lower priority: growth/recommendation heuristics, portfolio docs, seeds and demo scripts. `frontend/third_party/` is vendored third-party plugin code: only in scope if Link's own usage makes a flaw reachable; do not report issues that live purely inside vendored code.

## 3. How to exercise it

Everything is pre-fetched in the image; no network is needed.

- Go backend: `cd /src/server && go test ./...` runs the unit/handler suite (SQLite fixtures, `httptest`); `go test ./internal/handler/ -run <Name>` for one test. Binaries can be built with `go build ./cmd/api` and `./cmd/migrate`. Starting the full API needs MySQL/MinIO/Redis (see `docker-compose.yml`, `server/internal/config`), but most handler logic is directly testable without them.
- Flutter client: `cd /src/frontend && flutter test --no-pub $(find test -name '*_test.dart' ! -name widget_test.dart)` (the deterministic CI suite; `widget_test.dart` is a slow integration-style file). `flutter analyze --no-fatal-infos`.
- Rust photo pipeline: `cd /src/frontend/rust/link_core && cargo test`. Tests build PNGs in memory; add cases with crafted bytes as needed.
- Reproduce reported handlers with `httptest` against a SQLite fixture — prefer a failing Go test over prose.

## 4. How to rate severity

- **Critical**: authentication or admin-permission bypass; cross-user access to private messages, private/follower-only videos, or account takeover; SQL injection; SSRF reaching internal services; remote code execution or memory corruption in the Rust image pipeline; arbitrary file write / overwrite in object storage.
- **High**: IDOR on any user's posts, pets, listings, deals, disputes, notifications or settings; stored XSS/HTML injection on `/p/:code` or `/u/:id`; bypassing signed video-stream access control; path traversal; crashes/memory-safety issues in `link_core` reachable with a crafted image; leaking secrets or API keys to an attacker.
- **Medium**: rate-limit bypass enabling invite/credit/registration abuse; disclosure of private profile fields (phone, exact location); CSRF with meaningful state change; a client-side deep-link or intent flow that lets a malicious link perform authenticated actions; cheap remote resource exhaustion (e.g. unbounded image dimensions).
- **Low**: minor information disclosure, missing hardening with no concrete attacker path.

Unverified speculation is not a finding: every report needs a concrete attacker position and reproduction. Do not report pre-existing documented development defaults (the dev JWT secret, `mysql-url.local`, seed passwords) as vulnerabilities.

## 5. Anything to leave alone

- Generated code: `frontend/rust/link_core/src/frb_generated.rs`, `*.g.dart`, `generated_plugin_registrant.*`, generated Gradle/Flutter files.
- Test fakes and fixtures, `portfolio/`, and docs unless they claim a security property that the code violates.
- Deployment manifests (`deploy/`, `docker-compose*.yml`, Caddyfile) except where they expose a service/secret directly to untrusted users in a way the application does not intend.
- Pure style, lint, dependency freshness, and missing header hardening without a demonstrated impact.
