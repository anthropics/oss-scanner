# Threat model

This file is for the OSS Scanner. It describes Novu, the open-source notification infrastructure in the `novuhq/novu` monorepo. `SECURITY.md` (contact: security@novu.co) is the source of truth; this file repeats the parts that matter for a scan.

## What this project does and where untrusted input enters

Novu is a multi-tenant notification platform. Customers define workflows (email, SMS, push, chat, in-app) and trigger them through an API. The backend is a set of NestJS services backed by MongoDB and Redis:

- `apps/api`: the public REST API (`/v1`, `/v2`) and the dashboard API.
- `apps/worker`: consumes BullMQ jobs and executes workflow steps, renders templates and calls delivery providers and customer "bridge" endpoints.
- `apps/ws`: the WebSocket server that pushes in-app (Inbox) notifications to subscribers.
- `apps/webhook`: receives delivery-status webhooks from providers.
- `apps/inbound-mail`: an SMTP server that parses inbound email and routes it to workflows.
- `packages/framework` (`@novu/framework`): an SDK that runs inside customers' own servers and serves workflow definitions to Novu over HTTP ("bridge").
- `packages/js`, `packages/react`, `packages/nextjs`: client SDKs and the embeddable Inbox UI that run in end users' browsers.

Tenancy: Organization → Environment (development/production) → Subscribers. Every query must be scoped to the caller's organization and environment. **Cross-organization or cross-environment access is the most important class of bug.**

Untrusted input enters here:

- API requests authenticated with an environment API key (`Authorization: ApiKey ...`). The holder is trusted only within that one environment.
- Dashboard requests authenticated with a user JWT. Users are trusted only within the organizations they belong to, and only with their member role's permissions.
- Inbox / subscriber requests (`/v1/inbox/*`, the ws server). These come from end users' browsers with an application identifier and subscriber ID, optionally protected by an HMAC `subscriberHash`. A subscriber must never read or change another subscriber's notifications or preferences, and must never reach another environment's data.
- Trigger payloads, subscriber attributes, and template variables. These are rendered by the template engines (LiquidJS/Handlebars) into email HTML, SMS and chat bodies: look for template injection, sandbox escapes and HTML injection that reaches other users.
- URLs the platform fetches on a tenant's behalf: bridge URLs, outbound webhooks, HTTP-request steps, chat webhook URLs and provider endpoints. These are SSRF candidates (cloud metadata, internal services, the Mongo/Redis hosts).
- Provider webhooks to `apps/webhook`, and inbound SMTP mail to `apps/inbound-mail` (MIME parsing, attachments, sender spoofing into a tenant's workflow).
- In `@novu/framework`: HTTP requests from Novu Cloud to the customer's bridge endpoint, verified with an HMAC signature (`x-novu-signature`). A signature bypass, replay, or code execution through a crafted request is critical, because it runs on customers' servers.

Trusted actors, which the scanner must not treat as attackers:

- The operator who deploys Novu: environment variables, secrets, the database, Redis, and infrastructure.
- An organization owner/admin acting within their own organization, for actions the dashboard is designed to allow (including configuring their own bridge URL or provider credentials, except where that reaches Novu's own internal network — that is SSRF and in scope).

## Components that matter most and least

Most important. Read these first:

- `apps/api/src/app/auth`, `apps/api/src/app/shared` (guards, HMAC helpers), and anything that resolves organization/environment from a request.
- `apps/api/src/app/inbox`, `subscribers*`, `preferences`, `widgets`, and `apps/ws`: subscriber-facing endpoints.
- `libs/dal`: repositories and query building. Look for missing `_organizationId`/`_environmentId` filters and NoSQL operator injection.
- `libs/application-generic`: shared use cases, template compilation, bridge/HTTP execution, encryption of stored provider credentials.
- `apps/worker`: workflow execution, HTTP-request and webhook steps, template rendering.
- `packages/framework`: request handling and signature verification.
- `apps/api/src/app/integrations`, `environment-variables`, `outbound-webhooks`: stored secrets and their exposure to other roles or environments.

Still in scope, lower priority: `apps/webhook`, `apps/inbound-mail`, `packages/providers`, `packages/js` / `packages/react` (XSS in the Inbox rendering), `apps/dashboard`.

Out of scope:

- `enterprise/` and `.source/`: not in this repository (private, separately licensed) and empty in this build.
- `playground/`, `docs/`, `docker/`, `scripts/`, `_templates/`, `.github/`, `.cursor/`, `.agents/`, and `**/e2e/`, `**/*.spec.ts`, `**/*.test.ts` files.
- Third-party code in `node_modules`, except where Novu uses it unsafely.
- Development defaults in `.env.development` / `.env.test` / `.example.env` (example secrets, `DISABLE_USER_REGISTRATION=false`).

## How to exercise it

The image has every dependency installed and the backend built. To run the services offline:

1. `novu-services` starts MongoDB (`127.0.0.1:27017`) and Redis (`127.0.0.1:6379`).
2. `.env` files are already seeded in `apps/api/src`, `apps/worker/src` and `apps/ws/src`.
3. Start the API: `cd apps/api && NODE_ENV=test node dist/main.js` (port 1336 in test mode) or `pnpm start:test`. Start the worker the same way from `apps/worker` if a finding needs workflow execution.
4. Register two users in two organizations through the API to test tenant isolation; each gets its own environments and API keys.

Unit tests: `cd apps/api && pnpm exec cross-env NODE_ENV=test mocha --require @novu/testing/swc-register --exit 'src/**/*.spec.ts'`. E2E tests (`*.e2e.ts`) need the API and worker running.

## How we rate severity

- **Critical**: unauthenticated or cross-organization access to data or actions; RCE on Novu servers (template engine escape, deserialization) or on customers' servers through `@novu/framework`; HMAC/signature bypass in the framework bridge; reading decrypted provider credentials of another organization.
- **High**: cross-environment access within one organization (development key reaching production data); a subscriber reading or modifying another subscriber's data; SSRF that reaches internal services or cloud metadata; stored XSS in the dashboard or Inbox that runs in another user's session; privilege escalation between member roles.
- **Medium**: SSRF limited to blind requests; information disclosure of non-secret tenant metadata; authenticated NoSQL injection limited to the caller's own tenant; missing rate limiting on auth endpoints.
- **Low**: issues that need an operator misconfiguration, self-XSS, verbose errors.
- DoS is out of scope (per `SECURITY.md`) unless a single small unauthenticated request takes down a shared service.

## Anything to leave alone

- The out-of-scope list in `SECURITY.md` (clickjacking without sensitive actions, login/logout CSRF, MITM, missing security headers, email spoofing, non-sensitive cookie flags).
- Behaviour that only exists because `enterprise/` code is absent in this build.
- Known dependency CVEs already pinned in the `overrides` block of `pnpm-workspace.yaml`.
