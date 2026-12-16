# Threat model

This file is for Anthropic's OSS Scanner. It describes ActivityPub, the
multi-tenant ActivityPub server in `TryGhost/ActivityPub` that publishes Ghost
sites to the Fediverse and Bluesky. Ghost's security policy at
<https://docs.ghost.org/security/> is the source of truth; this file repeats
the parts that matter for a scan.

## What this project does and where untrusted input enters

One deployment serves many Ghost sites. Each site is a tenant, identified by the
request's `Host` (see `src/http/host-data-context-loader.ts`), with one
ActivityPub account. The service is a Hono and Fedify app (`src/app.ts`) backed
by MySQL, with a message queue for delivery.

Untrusted input enters in these places:

- Federation endpoints served to the whole internet: inboxes and the shared
  inbox, actor, object, outbox, followers, following and liked collections,
  WebFinger, NodeInfo and `/.well-known/atproto-did`. Any remote server, real
  or malicious, can send activities here. Fedify verifies HTTP signatures.
- Content fetched from remote servers: actors, notes, articles, replies, media
  URLs, WebFinger responses and Bluesky data. All of it is attacker-controlled
  and is stored, rendered in Ghost Admin, and re-served to other sites.
- The client API under `/.ghost/activitypub/` used by Ghost Admin, authenticated
  with an RS256 identity token that Ghost signs, verified against the site's
  JWKS (`src/http/middleware/role-guard.ts`).
- Webhooks from Ghost (post published, updated, deleted), authenticated by an
  HMAC in `x-ghost-signature` with the site's `webhook_secret` (`src/app.ts`).
- Site registration, and media uploads through `media.controller.ts`.

The attackers we care about most:

- A remote Fediverse or Bluesky actor, or a malicious server, sending crafted
  activities, objects or responses.
- An anonymous internet user calling any endpoint.
- The staff of one Ghost site acting against another site on the same
  deployment. Tenant isolation is the most important boundary.

Trusted actors, which the scanner must not treat as attackers:

- The operator of the deployment: environment variables, database, queue,
  storage buckets and infrastructure.
- The Owner and Administrators of a Ghost site, for actions on their own site.
  The client API only accepts these two roles.
- Ghost itself, when it presents a valid webhook signature or identity token
  for its own site.

## Components that matter most and least

Most important. Read these first:

- Tenant resolution and isolation: `src/http/host-data-context-loader.ts`,
  `src/http/middleware/`, and every view and repository query that must be
  scoped to the current site or account. Reading or changing another site's
  data, followers, notifications or keys is the top risk.
- Authentication: `role-guard.ts` (token verification, JWKS fetching and
  caching, key confusion, audience and algorithm checks) and the webhook HMAC
  check in `src/app.ts`.
- Inbound federation: `src/dispatchers.ts`, `src/activity-handlers/`,
  `src/activitypub/`. Look for activities that are accepted without proof that
  the sender owns the object or actor (spoofed `Delete`, `Update`, `Move`,
  `Undo`, or `Announce`), and for objects whose `id` origin does not match
  where they were fetched from.
- Outbound requests: `src/lookup-helpers.ts` and anything that fetches remote
  URLs, including media. SSRF to private addresses must stay blocked outside
  local development.
- Stored content: HTML and URLs from remote posts and profiles that are saved
  and later served to Ghost Admin or other servers. Look for missing
  sanitisation that enables XSS in Ghost Admin.
- `src/storage/`: uploaded files, file names, MIME types, and path handling.
- SQL built with `whereRaw` or `raw` in repositories and views.

Still in scope, lower priority: the Bluesky integration (`src/integration/`),
feeds, notifications, search, explore and recommendations, and the queue
handlers in `src/mq/` and `src/events/`.

Out of scope:

- `features/`, `dev/`, `docs/`, `adr/`, `.github/`, and test files and fixtures.
- Development and test settings: `SKIP_SIGNATURE_VERIFICATION`,
  `ALLOW_PRIVATE_ADDRESS`, `NODE_TLS_REJECT_UNAUTHORIZED=0`, and anything only
  enabled when `NODE_ENV` is a local environment.
- Third-party code in `node_modules`, including Fedify itself, unless this
  project uses it unsafely.

## How to exercise it

The Dockerfile installs every dependency and builds `dist/app.js`. The scan has
no network, so everything is already present. The image includes MySQL 8.4
with every migration applied to the `activitypub` database, and Redis. Run
`start-services` first to start both. The connection settings are already in
the environment.

- Unit tests: `pnpm exec vitest run --dir src '.unit.test.ts'`.
- Integration tests: `pnpm exec vitest run --dir src '.integration.test.ts'`,
  after `start-services`. Each test clones the schema into its own database.
  Three files fail offline and can be ignored: `src/events/pubsub.integration.test.ts`
  and `src/storage/image-storage.service.integration.test.ts` need the Google
  Pub/Sub and Cloud Storage emulators, and the `getFollowsByRemoteLookUp` tests
  in `account.follows.view.integration.test.ts` fetch from the network.
- One file: `pnpm exec vitest run <path>`.
- The schema is in `migrate/schema.sql`; `AGENTS.md` and `adr/` explain the
  architecture, including hash-based lookups on `ap_id` columns.

## How you rate severity

Rate by the privilege the attacker needs and what they gain. State the
attacker's starting privilege in every report: remote actor or server,
anonymous, or staff of another site.

Critical:

- Remote code execution.
- Reading or using another site's private keys, which lets an attacker sign
  activities as that site.
- Authentication bypass that gives access to a site's client API without a
  valid token from that site.
- SQL injection reachable by a remote actor or anonymous user.

High:

- Cross-tenant access: one site reading or changing another site's data.
- Impersonation: a remote actor making the server accept or show content as if
  it came from another actor or site, such as deleting or editing someone
  else's post or forging a follow.
- Forging a webhook from Ghost.
- SSRF that reaches internal network addresses or cloud metadata.
- Stored XSS from remote content that runs in Ghost Admin.

Medium:

- Leaking non-public data of a site, such as blocks, notifications or
  follower lists that should be private, to remote servers or anonymous users.
- Bypassing a block, so a blocked actor can still deliver to or interact with
  a site.
- SSRF limited to public addresses that can be used to amplify requests.

Low:

- Information disclosure without direct impact.
- Issues that need an unusual operator configuration to exploit.

## Anything to leave alone

- Denial of service, rate limiting and resource exhaustion, including large or
  deeply nested activities, unless a single small request takes the service
  down.
- Spam and unwanted content from remote servers that the protocol allows.
- Public data served by design: public posts, profiles, collections,
  WebFinger and NodeInfo.
- Anything a site's Owner or Administrator can do to their own site.
- Vulnerabilities in third-party dependencies, unless this project's own code
  makes an otherwise unreachable flaw exploitable.
