# Threat model

This file is for Anthropic's OSS Scanner. It describes Ghost, the open-source
publishing platform in the `TryGhost/Ghost` monorepo. The security policy at
<https://docs.ghost.org/security/> and `SECURITY.md` are the source of truth;
this file repeats the parts that matter for a scan.

## What this project does and where untrusted input enters

Ghost is a Node.js (Express) server that renders a public site from Handlebars
themes, serves a React Admin app at `/ghost/`, and exposes several HTTP APIs:

- The Content API (`/ghost/api/content/`): read-only, public, authenticated with
  a Content API key that is embedded in public pages and is not a secret.
- The Members API (`/members/api/`): sign-up, sign-in by magic link or code,
  account management, newsletters, comments, Stripe checkout and gifts, used
  by anonymous visitors and signed-in members.
- The Admin API (`/ghost/api/admin/`): used by staff users with a session
  cookie and by integrations with Admin API keys (JWTs).
- The public site: theme routes, dynamic routing, search, RSS, sitemaps,
  card assets, image resizing (`/content/images/size/...`), link redirects, and
  `/.well-known/`.
- Webhook receivers and callbacks: Stripe webhooks, webmentions, ActivityPub,
  OAuth or SSO callbacks.
- Outbound requests made on behalf of a user: oEmbed and bookmark-card fetching,
  the media inliner, webmention discovery, recommendations, and image size
  fetching. These are SSRF surfaces; `ghost/core/server/lib/request-external.js`
  is the guard.

The attackers we care about most:

- Anonymous visitors to the public site and the Members API.
- Signed-in members (free or paid) acting against other members, against
  content they have not paid for, or against staff.
- Staff users with a lower role (Contributor, Author, Editor, Super Editor)
  acting beyond what their role allows. See the role section below.
- Holders of a Content API key, which is public by design.

Trusted actors, which the scanner must not treat as attackers:

- The operator: the person with access to the server, its config files,
  environment variables, database, file system and installed adapters.
- The Owner and Administrator roles, for anything the Admin app is designed to
  let them do. That includes uploading themes, `routes.yaml`, redirects, content
  imports, code injection, and configuring integrations and webhooks.
- Integrations holding an Admin API key, which have Administrator-like access.
- Staff users publishing scripts, HTML, SVGs or embeds in content. See
  "Anything to leave alone".

## Staff roles

Every staff account is invited by an Administrator, and all staff are trusted to
create content. Within that trust, the role boundaries still matter:

- Contributor: can draft their own posts but cannot publish them.
- Author: can publish their own posts, cannot edit other users' posts.
- Editor: can manage all posts, tags and Authors/Contributors.
- Super Editor: Editor plus member management.
- Administrator and Owner: full control. Only the Owner can transfer ownership.

A lower role that reads or changes data its role should not reach, escalates to
a higher role, or takes over another staff account is in scope. The
permissions fixtures in `ghost/core/server/data/schema/fixtures/fixtures.json`
and the permission checks in `ghost/core/server/auth/permissions/` and
`ghost/core/server/api/endpoints/utils/permissions.js` define the intended
behaviour.

## Components that matter most and least

Most important. Read these first:

- `ghost/core/server/services/members/` and `ghost/core/server/web/members/`:
  magic links, sign-in codes, member sessions (`members-ssr.js`), single-use
  tokens, account updates, newsletter preferences, content gating
  (`content-gating.js`), Stripe checkout, gifts and offers.
- `ghost/core/server/auth/`: staff sessions, device verification, 2FA,
  password reset, invites, setup, Admin API key authentication, and the staff
  permission checks.
- The permission configs of each endpoint in `ghost/core/server/api/endpoints/`.
- `ghost/core/server/api/endpoints/utils/` and the input serializers and
  validators: filtering (NQL), `include`, `fields`, `order`, and limit handling
  that reach the database. Ghost uses Knex and Bookshelf; any raw SQL built from
  user input is a finding.
- `ghost/core/server/web/query-parameter-policy/`: the query parameter
  allowlist for public endpoints.
- `ghost/core/frontend/`: theme rendering, helpers, routing, and content gating
  of paywalled posts (for example leaking members-only content into RSS,
  search, the Content API or excerpts).
- File and image handling: uploads (`images`, `media`, `files`), SVG and
  filename sanitisation, image resizing, and the storage adapter in
  `ghost/core/server/adapters/storage/`. Look for path traversal and stored XSS
  served from the site's origin.
- Outbound requests: oEmbed (`services/oembed/`), the media inliner,
  webmentions, recommendations, `lib/image/`, `lib/request-external.js`.
- Comments (`services/comments/`, `clients/comments-ui/`): content from members
  is rendered to other members and staff.
- Public browser apps that render untrusted data on the site's origin:
  `clients/portal/`, `clients/comments-ui/`, `clients/signup-form/`,
  `clients/sodo-search/`.
- Stripe integration (`services/stripe/`): webhook verification and anything
  that would let a member get paid access without paying.

Still in scope, lower priority: newsletters and email rendering
(`services/email-service/`, `koenig/kg-*` renderers), webhooks, ActivityPub,
automations, link tracking and redirection, the Admin app in `clients/admin/`,
and the Koenig packages in `koenig/`.

Out of scope:

- `ghost/test/`, `e2e/`, fixtures, `docs/`, `.github/`, `docker/` and
  `tools/`: tests, dev tooling and CI.
- Development-only behaviour, such as `NODE_ENV=development` defaults, the
  local dev mail transport, and `enableDeveloperExperiments`.
- Third-party code in `node_modules`, and the bundled themes
  (`ghost/content/themes/`), which live in their own repositories.

## How to exercise it

The Dockerfile installs the workspace and builds Ghost Core and Admin. The scan
has no network, so every dependency is already present.

- Run the server tests from `ghost/`. `pnpm test:unit` needs nothing else.
  `pnpm test:integration` and `pnpm test:e2e` need MySQL: run `start-mysql`
  first, which starts the server the image includes (root/root on
  127.0.0.1:3306). To run one file, use
  `pnpm exec vitest run -c vitest.config.db.ts <path>`. The suites mock all
  external network access. The API
  tests in `ghost/test/e2e-api/` show the intended permission behaviour for
  each role and are the best template for a proof of concept; see
  `ghost/test/README.md` for the request agents and fixtures
  (`agentProvider.getAdminAPIAgent()`, `getMembersAPIAgent()`,
  `getContentAPIAgent()`, `fixtureManager.init('users')`, and so on).
- To run a live server, run
  `NODE_ENV=development node --conditions=source --import=tsx index.js` in
  `ghost/`. It uses SQLite, listens on `http://localhost:2368`, and serves the
  built Admin at `/ghost/`; create the Owner at `/ghost/#/setup`. Outbound
  email fails without a mail server, which does not block testing.

## How you rate severity

Rate by the privilege the attacker needs and what they gain. State the
attacker's starting privilege in every report: anonymous, member, paid member,
Contributor, Author, Editor, Super Editor, or Administrator.

Critical:

- Remote code execution from any actor below Administrator.
- Authentication bypass that gives an anonymous attacker a staff session, an
  Admin API key, or takeover of a staff account.
- SQL injection reachable without a staff account.
- Arbitrary file read or write on the server reachable without a staff account.

High:

- Takeover of a member account, or signing in as another member, from an
  anonymous attacker or another member.
- Privilege escalation between staff roles, such as a Contributor or Author
  gaining Editor or Administrator abilities, or any role reading or changing
  data its permissions do not allow.
- SQL injection, path traversal or RCE that needs a staff role below
  Administrator.
- Stored XSS from an anonymous attacker or member (for example through
  comments, member names, or sign-up fields) that runs in a staff session or on
  the site's origin for other visitors.
- SSRF that reaches internal network addresses or cloud metadata.
- Reading paid or members-only content without the required access, at scale.
- Leaking secrets: password hashes, session secrets, Admin API keys, Stripe
  keys, or member personal data to someone not allowed to see it.

Medium:

- CSRF on a state-changing endpoint with real impact.
- Member data or email address enumeration beyond what sign-up necessarily
  reveals.
- Bypassing a paywall for a single post or a limited excerpt.
- Open redirects that can be chained into token theft.
- Reflected XSS on the site's origin.

Low:

- Information disclosure without direct impact, such as internal IDs or
  timestamps of non-public resources.
- Issues that need an unusual operator configuration to exploit.

## Anything to leave alone

Ghost's security policy explicitly does not consider these vulnerabilities, so do
not report them:

- XSS, script injection or HTML injection by any staff user (Contributor and
  above) through content, code injection, themes, SVG or file uploads, embeds
  or settings. Staff are trusted to publish arbitrary JavaScript; this is a
  feature of the CMS. A staff user acting outside their role's permissions
  through some other route is still in scope.
- Anything an Owner, Administrator, or Admin API integration can do through a
  feature designed for them, including uploading themes, routes, redirects and
  imports, and configuring webhooks to arbitrary URLs.
- Brute force, rate limiting, DoS and DDoS, resource exhaustion, ReDoS without
  a practical exploit, phishing, text injection and social engineering.
- Open API endpoints serving public data, and disclosure of the Content API key
  or the Ghost version number.
- HTTP sniffing or tampering, missing security headers, clickjacking with
  minimal impact, and missing DMARC or SPF records.
- Vulnerabilities in third-party dependencies, unless Ghost's own code makes an
  otherwise unreachable flaw exploitable.
