# RubyGems.org threat model

## What this project is

The Rails application behind rubygems.org, the gem host for the Ruby community. It receives gems (`gem push`),
serves the metadata that `gem install` and Bundler resolve against (the compact index and the JSON, YAML and Marshal
APIs), and has a web UI for accounts, gem ownership and organizations, plus an admin area for the team that runs the
service.

In production the app sits behind Fastly, stores gem files and compact index files in S3, and uses PostgreSQL,
Memcached and OpenSearch. Background work runs in GoodJob; Fastly logs are processed from SQS by Shoryuken.

This is supply-chain infrastructure. The findings that matter most are the ones that let someone publish, replace or
yank a gem they do not own, change what clients are told to install, or take over an account, an organization or an
API key that can do those things.

## Roles and trust

Untrusted, from least to most privileged:

- An anonymous Internet user sending HTTP requests to the web UI or the API.
- A registered user. Sign-up is open and free, so anything "any signed-in user" can do is close to unauthenticated.
  A registered user can create API keys, push new gem names and register webhooks. Some features, organizations
  among them, are switched on per user with Flipper (`app/models/feature_flag.rb`); reaching a flagged feature without
  the flag is a finding.
- A gem owner or maintainer, and an organization member. Ownership and membership carry roles (`lib/access.rb`:
  maintainer, admin, owner). A lower role must not reach what a higher role can do, and no role on one gem or
  organization gives rights over another.
- The holder of an API key. Keys carry scopes and can be limited to one gem (`app/models/api_key.rb`). Assume keys
  leak: a key must never do more than its scopes, its gem scope and its owner's MFA settings allow. Keys issued through
  OIDC (trusted publishing and API key roles) are short-lived and must stay within the policy that issued them.
- The author of an uploaded `.gem` file. Everything in the package is attacker-controlled: the tar structure, the
  gemspec YAML, metadata, file names and contents, signatures and Sigstore attestation bundles.
- A CI job presenting an OIDC token. The JWT is untrusted until its issuer, signature, time claims and access policy
  are checked.
- Senders of inbound webhooks: SendGrid events, HookRelay delivery reports, and GitHub and deps.dev secret scanning
  alerts. Each has its own authentication and is untrusted until that passes.
- Admins. An admin signs in with GitHub OAuth and must be a member of the `rubygems` GitHub organization.
  The mounted tools (GoodJob, Maintenance Tasks, PgHero, Flipper, Blazer) also need the `rubygems-org` team, and Avo
  resources and actions are governed by the policies under `app/policies/admin/`. The admin area is fully in scope:
  admins are not assumed to be trusted beyond their role. Report an admin without the required team reaching a tool
  or action, a policy that allows more than its siblings suggest was intended, input handled unsafely in admin screens
  or actions (injection, XSS, CSRF against an admin), and admin changes that escape the audit trail (`Audit`,
  `AvoAuditable`). What the tools do by design for a `rubygems-org` team member is not a finding: Blazer runs SQL,
  PgHero shows database internals, Maintenance Tasks run the tasks in `app/tasks/maintenance/`.

Trusted:

- People with access to the infrastructure: deploys, environment variables and secrets, the database, S3 buckets and
  the Fastly configuration. `secret_key_base` and the Rails credentials are secret.
- The CDN, when a request carries a valid `RUBYGEMS-PROXY-TOKEN` (`lib/gemcutter/request_ip_address.rb`). A request
  without it must not be believed about client IP or GeoIP headers.
- GitHub as the identity provider for admin OAuth and for Actions OIDC tokens, and the keys those services publish.
- Operator scripts in `script/` and rake tasks in `lib/tasks/`, which are run by hand by trusted operators.

## Where untrusted input enters

- **Gem push.** `POST /api/v1/gems` -> `Api::V1::RubygemsController#create` -> `Pusher` (`app/models/pusher.rb`).
  Along the way: `Gem::Package` parsing, gemspec YAML validation (`lib/gem_validator/`, the `yaml-schema` gem,
  `config/initializers/gem_safe_yaml.rb`), `SpecificationPolicy`, `PushPolicy`, gem name rules (`lib/patterns.rb`,
  `GemTypo`, `GemNameReservation`, `PrefixReservation`), Sigstore attestation verification, ownership and organization
  claims for new names, and MFA requirements. After the write: `RubygemFs` storage keys, `Indexer`, compact index
  files (`lib/compact_index/`, `GemInfo`, the `Upload*FileJob` jobs), and contents extraction
  (`StoreVersionContentsJob`, `RubygemContents`, `GemPackageEnumerator`, libmagic through `ruby-magic`).
- **API key authentication.** The `Authorization` header is hashed and looked up
  (`Api::BaseController#authenticate_with_api_key`). Scope checks, gem scope checks, the `OTP` header, and the
  WebAuthn flow for the CLI (`Api::V1::WebauthnVerificationsController`, `WebauthnVerificationsController`).
- **OIDC.** `POST /api/v1/oidc/trusted_publisher/exchange_token` and
  `POST /api/v1/oidc/api_key_roles/:token/assume_role`: `JwtValidation`, `OIDC::AccessPolicy`,
  `OIDC::TrustedPublisher::GitHubAction`, pending trusted publishers (which may create a gem name), replay protection
  (`OIDC::TokenExchange`), and the jobs that refresh provider configuration and JWKS.
- **Account flows in the web UI.** Sign-up, sign-in (Clearance), password reset, email confirmation and change,
  TOTP, WebAuthn and recovery codes (`RequireMfa`, `app/models/concerns/user_*_methods.rb`), re-verification before
  sensitive pages (`SessionVerifiable`), API key management, account deletion. Token lifetimes are in
  `config/application.rb`.
- **Ownership and organizations.** Adding, confirming and removing owners, role changes, gem transfers, organization
  onboarding, memberships and invitations, teams and gem name reservations. Authorization is in the Pundit policies
  under `app/policies/` (web) and `app/policies/api/` (API).
- **Yank.** `DELETE /api/v1/gems/yank` -> `Api::V1::DeletionsController` -> `Deletion`.
- **Public read endpoints.** Search and autocomplete (`ElasticSearcher`, `SearchQuerySanitizer`, the query reaches
  OpenSearch), the v1 and v2 APIs in JSON, YAML and Marshal (`/api/v1/dependencies`), the compact index (`/versions`,
  `/info/:gem_name`, `/names`), version contents (`Api::V2::ContentsController`), Atom feeds, paging and sorting
  parameters.
- **Stored data rendered to other users.** Gem summaries, descriptions, metadata links and file contents; profile
  and organization fields; Markdown (`lib/gemcutter/markdown.rb`, kramdown then the Rails sanitizer). The content
  security policy is in `config/initializers/content_security_policy.rb` and `ApplicationController`.
- **Requests the server makes because of user data.** Webhooks (`WebHook`, `NotifyWebHookJob`, sent through
  HookRelay; `POST /api/v1/web_hooks/fire`), linkback verification of user-supplied URLs (`VerifyLinkJob`, which
  relies on `faraday-restrict-ip-addresses`), the avatar proxy (`AvatarsController`), OIDC provider discovery.
- **Inbound webhooks.** `/sendgrid_events` (HTTP basic auth), `/api/v1/web_hooks/hook_relay_report`
  (`Api::V1::HookRelayController`), `/api/v1/api_key/revoke` (`lib/secret_scanning.rb`, an ECDSA signature checked
  against keys fetched from GitHub or deps.dev).
- **Request metadata.** Client IP and GeoIP headers, the Host header, cookies (`config/initializers/cookie_rotator.rb`,
  `session_store.rb`), `Rack::Sanitizer`, and the `Rack::Attack` throttles in `config/initializers/rack_attack.rb`.
  Responses are cached by a shared CDN, so an authenticated or per-user response that goes out cacheable is a leak;
  see `deny_shared_cache` and the surrogate key helpers.
- **The admin area.** `/admin` (Avo resources and actions in `app/avo/`), the mounted engines in `config/routes.rb`,
  `Gemcutter::Middleware::AdminAuth`, `Constraints::Admin`, `GitHubOAuthable`, and the OAuth callback in
  `OAuthController`.
- **Stored data read back by jobs.** `app/jobs/`, `app/tasks/maintenance/`, and `FastlyLogProcessor`, which reads
  the Fastly log files in S3 that SQS messages point to.

## Components that matter most

1. The gem push pipeline and the gem namespace: who may publish which name and version.
2. Authentication and authorization: sessions, MFA, API keys and scopes, OIDC trusted publishing, ownership and
   organization policies.
3. Integrity of what clients install: compact index and info files, checksums, storage keys, yanks.
4. Account recovery and email flows.
5. The admin area: who gets in, what each role can do, and the audit trail.
6. Outbound fetches and inbound webhooks.
7. Output encoding, the content security policy and CDN caching.

Still in scope, but less important: static pages, stats and news pages, view components, locale files.

Dependencies are in scope when the flaw is reachable through rubygems.org. If the bug is inside a gem this project
uses (Rails, Clearance, Avo, Pundit, webauthn, sigstore, kramdown and so on), report it, name the gem and version from
`Gemfile.lock`, show the rubygems.org request that reaches it, and say whether rubygems.org can work around it.
The same applies to the pinned browser libraries in `vendor/javascript/`.

Not part of this project: the `gem` and Bundler clients (they live in rubygems/rubygems), the contents of gems that
users host on the service, and infrastructure kept in other repositories (Fastly VCL, Kubernetes manifests).

## How to exercise it

The checkout is at `/src` with all gems installed. PostgreSQL, Memcached and OpenSearch are in the image but stopped.
Start them first; it is safe to run again:

```sh
rubygems-services-start
```

Tests (Minitest, with shoulda-context and FactoryBot):

- `bin/rails test test/integration/push_test.rb` runs one file; add `:LINE` or `-n /pattern/` for one test.
  `bin/rails test` runs everything except system tests. `bin/rails test:system` runs the browser tests in headless
  Chromium through Playwright.
- Good starting points for a reproducer: `test/integration/` (full-stack requests, for example `push_test.rb`),
  `test/functional/api/v1/` (API controllers), `test/policies/` (authorization), `test/models/`, `test/jobs/`.
  Factories are in `test/factories/`. `test/helpers/gem_helpers.rb` builds `.gem` files in memory (`build_gem`,
  `build_gem_raw`, `new_gemspec`), which is the easiest way to craft a hostile package.
- `bin/rails runner '...'` runs code against the development database.
- The test environment is not production. It turns CSRF protection off, raises exceptions instead of rendering
  error pages, mocks S3 (`RubygemFs.mock!`), stubs the network with WebMock and uses the minimum bcrypt cost. Say
  which of these a finding depends on, and confirm in the code that production behaves the same way.

A running server:

```sh
rubygems-services-start
bin/rails searchkick:reindex CLASS=Rubygem   # OpenSearch starts empty each time
bin/rails server                             # http://localhost:3000
```

The development database is seeded from `db/seeds.rb`:

- Users `gem-author@rubygems-test.org`, `gem-maintainer@rubygems-test.org`, `gem-user@rubygems-test.org` and
  `security@rubygems.org`, all with the password `super-secret-password`.
- Gems `rubygem0` (owned by gem-author), `rubygem1` (gem-author and gem-maintainer) and `rubygem2` (owned by the
  organization `gem-org`).
- An API key for gem-author with the `push_rubygem` scope. Its plain value is `gem-author-key`. Build a test gem
  with `gem build`, then push it either way:

  ```sh
  curl -H 'Authorization: gem-author-key' -H 'Content-Type: application/octet-stream' \
       --data-binary @hola-0.0.1.gem http://localhost:3000/api/v1/gems
  GEM_HOST_API_KEY=gem-author-key RUBYGEMS_HOST=http://localhost:3000 gem push hola-0.0.1.gem
  ```
- Two admin records: `rad_admin` (an admin, on the `rubygems-org` team) and `not_an_admin`. The admin area is at
  `http://localhost:3000/admin`. The image has the open-source Avo only, because Avo Pro needs a licence key. Admin
  features that depend on Avo Pro cannot be run here and tests that call `requires_avo_pro` skip, so review those
  parts from the source in `app/avo/` and `app/policies/admin/`.
- The development environment has sign-in shortcuts that need no password: `GET /session/development_log_in_as/<user id>`
  for a user and `GET /oauth/development_log_in_as/<admin id>` for an admin. Look the ids up with
  `bin/rails runner 'puts User.pluck(:id, :handle).inspect, Admin::GitHubUser.pluck(:id, :login).inspect'`.
- Mail is not sent. In development it is kept by letter_opener and shown at `http://localhost:3000/letter_opener`,
  which is where reset and confirmation links appear.
- Gem files pushed to the development server are stored under `/src/server/`.

There is no network during a scan. Outbound calls (HookRelay, Gravatar, GitHub, Pwned Passwords, the Avo licence
check) fail or time out on a running server, and the tests stub them.

One part of the push path does not run without a network: Sigstore attestation verification. `Pusher#sigstore_verifier`
calls `Sigstore::Verifier.production`, which refreshes Sigstore's trust root from `tuf-repo-cdn.sigstore.dev` on every
push, through RubyGems' own HTTP client, which the tests' WebMock stubs do not cover. Offline, a push that carries
attestations ends with `Error verifying sigstore attestation`, and the tests that build the real verifier fail for
that reason alone: `PushTest#test_multipart`, and the attestation cases in `test/integration/pusher_test.rb` and
`test/models/pusher_test.rb`. Those failures are not findings. To exercise the verification logic itself, build the
verifier from the trust root the sigstore gem keeps on disk. This has been checked in the image with no network:
`Sigstore::Verifier.production(trust_root: Sigstore::TrustedRoot.production(offline: true))` returns a verifier and
logs `Offline mode: using cached trusted root`. In a test, put it in place with
`Pusher.any_instance.stubs(:sigstore_verifier).returns(...)`. The cached root is not refreshed during a scan, so say
so in a report whose result depends on it.

In development, code under `app/` and most of `lib/` reloads on the next request; restart the server after changing
anything under `config/`. `bin/rubocop` checks style and `bin/brakeman` runs static analysis. `config/brakeman.ignore`
lists the Brakeman warnings the maintainers have reviewed and accepted.

## How we rate severity

Rate what the reproducer shows against the production configuration, not what might be possible.

- **Critical.** Publishing, replacing or yanking a gem version without being an authorized owner, or changing what
  clients are served for it (compact index, checksums, the gem file). Taking over another user's account or an
  organization: authentication bypass, forging or reusing a session, reset or confirmation token, bypassing MFA
  without the second factor. Obtaining an API key, or an OIDC-issued key, that the access policy should have refused,
  including claiming a gem name through a pending trusted publisher that is not yours. Remote code execution in the
  web or worker processes. SQL injection. Reading stored credentials (password hashes, TOTP seeds, API key hashes,
  OAuth tokens). Reaching the admin area without being an admin. Server-side request forgery that reaches internal
  addresses or cloud metadata and returns the response.
- **High.** An API key acting outside its scopes or its gem scope. Skipping an MFA requirement when the attacker
  already holds the password or key. Stored XSS in a page other users see, when it runs despite the content security
  policy. CSRF on an action that changes ownership, membership, keys or credentials. Reading another user's private
  data (email address, API key metadata, security events, unconfirmed ownerships, organization membership). An admin
  reaching a tool or action their role does not allow, or changing data without an audit record. Blind SSRF.
  Forging an inbound webhook (SendGrid, HookRelay, secret scanning). A per-user response served from the shared
  cache to someone else.
- **Medium.** Denial of service from one small request: a slow regular expression, an expensive query, or a small
  upload that expands without bound while the gem is parsed. Raise it to high only if it can stop gem pushes or
  installs for everyone. XSS that the content security policy blocks, or that needs unusual interaction. Open
  redirect. Bypassing typosquatting protection, reserved names or prefix reservations. Header injection. Disclosure
  of internal data that is not secret.
- **Low.** Missing or bypassable rate limits with no other weakness. Learning whether an account or email address
  exists. Denial of service that needs a flood of requests or very large payloads. Hardening gaps and issues that
  need unlikely preconditions.

Rate a bug inside a dependency by what it allows through rubygems.org, on the same scale.

Low-severity findings are wanted; do not drop them. Say plainly when a finding is in one of the low classes above so
that it can be triaged quickly.

## Anything to leave alone

- Helpers that exist only in the development and test environments (`Rails.env.local?`): the
  `development_log_in_as` routes for users and admins, `ClearanceBackdoor`, the default SendGrid webhook password,
  the letter_opener and Lookbook mounts, full error pages, and the open-source Avo standing in for Avo Pro. Report one
  of these only if you can show from the code that it is reachable in the production or staging environment.
- The credentials in `db/seeds.rb`, the certificates and keys under `test/`, and the passwords in
  `config/database.yml.sample` are fixtures, not secrets.
- A Brakeman warning already listed in `config/brakeman.ignore`, unless you can show that it is exploitable.
