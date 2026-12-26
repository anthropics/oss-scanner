# Threat model

## What this project does
Tolgee is a localization platform: a multi-tenant web application where organizations keep translation projects. It runs as a public cloud service (app.tolgee.io) and is self-hosted by other companies, often reachable from the internet. The backend is Kotlin and Spring Boot with PostgreSQL, the frontend is React.

Most important assets: the server's own secrets (environment variables, configuration, JWT signing secret, database credentials, cloud storage and LLM provider keys), the separation between organizations and projects, and user accounts.

## Who the attackers are
- **Anonymous** visitors who can reach the HTTP port.
- **Any registered user.** On the cloud service anyone can register and create an organization and projects. Being the owner of your own organization is therefore not a privileged position: "requires a project admin" means "anyone" unless the target is somebody else's project.
- **Low-privileged members** of an organization or project, and holders of API keys or OAuth tokens with limited scopes, who try to exceed them.
- **Remote servers** that Tolgee contacts because a user configured their URL.

Server administrators are trusted, as is everyone who controls the server's configuration or environment.

## Where untrusted input enters, in order of importance
1. **File import.** Users upload localization files and ZIP archives that we parse: `.properties`, XML based formats (Android, Compose, Apple stringsdict, XLIFF, RESX, TMX), JSON, YAML, PO, strings, CSV, XLSX and others. Past incident: variable interpolation in the `.properties` parser allowed reading files and environment variables (GHSA-r29x-fr33-vmfc). Look for anything a parser does beyond reading data: interpolation, includes, external entities, object deserialization, type tags, formula or template evaluation, path traversal, decompression bombs. Code: `backend/data/src/main/kotlin/io/tolgee/formats`, `.../service/dataImport`, `.../service/projectExportImport`, and `ee/backend/app/.../translationMemory/tmx`.
2. **Server-side requests to user-supplied URLs.** Webhooks, content delivery storage (S3 endpoint, Azure connection string), LLM provider URLs, SSO provider URLs and OAuth client metadata documents. Guards: `UrlSecurity` and `SsrfSafeRequestFactoryProvider`. Look for outbound requests that skip them, and for bypasses through redirects, DNS rebinding, address encodings or SDK-specific settings.
3. **Authentication and authorization.** JWT sessions, project API keys (`tgpak_`), personal access tokens (`tgpat_`), OAuth 2 access and refresh tokens (`tgoat_`, `tgort_`), third-party login, SSO, MFA, passkeys and invitations. Authorization is declared with annotations and enforced by interceptors in `backend/security`. Look for endpoints without a check, checks on one ID while another ID is used, scopes that can be exceeded, and paths that reach the same service without the REST checks: MCP tools (`backend/app/.../mcp`), WebSocket subscriptions and batch jobs.
4. **Templates and expressions.** Any path where user text (an organization or project name, a translation, a prompt) reaches a template or expression evaluator. Emails use Thymeleaf; AI prompts use Handlebars and are written by users on purpose, so only an escape from the prompt's variables is a finding. Past incident: GHSA-x6q8-3vmx-782f.
5. **Stored content shown to others.** Translations, comments, key descriptions, names, avatars and screenshots rendered in the webapp, in emails or in exported files.

## Components
- In scope: `backend/`, `ee/` and `webapp/`.
- Low priority: `email/` and `library/`, except where user input passes through them.
- Out of scope: `e2e/`, test code, `backend/development`, `backend/testing`, `storybook-tolgee-addon/`, `scripts/`, `docker/` development stacks, and everything that needs `tolgee.internal.*` properties, such as `/internal/**` endpoints. These properties are for development and tests only, and `disable-url-ssrf-protection` turns a guard off on purpose.

## How to exercise it
- `tolgee-start` runs the packaged app on http://localhost:8080 with authentication on, open registration and the user `admin` / `admin`. The log is `/var/log/tolgee.log`. It runs `/src/build/libs/tolgee.jar`; rebuild that with `cd /src && ./gradlew --offline packResources` after a change.
- The API description is at http://localhost:8080/v3/api-docs.
- `tolgee-test <gradle arguments>` runs Gradle offline against a local PostgreSQL, for example `tolgee-test :data:test --tests '*PropertiesFileProcessorTest'`. Modules with tests: `:data`, `:server-app`, `:ee-test`, `:security`. Always pass `--tests`; the full suites take hours.
- Tests that start Redis or Azurite need Docker and cannot run here.
- The `ee-test` configuration disables the SSRF guard. Do not take that as the production behaviour.
- A user-supplied URL finding can be shown with a listener on localhost in the app started by `tolgee-start`, where the guard is on.

## How we rate severity
- **Critical:** remote code execution, reading server files, environment variables or secrets, authentication bypass, or access to other organizations' data at scale, when an anonymous or any self-registered user can do it.
- **High:** reading or changing data of an organization or project the attacker does not belong to, account takeover, becoming a server administrator, SSRF that returns the response or reaches cloud metadata, stored XSS that runs in another user's session without unusual interaction.
- **Medium:** exceeding one's scopes or role inside an organization one already belongs to, blind SSRF, XSS that needs significant interaction, and denial of service of the whole server by a single cheap request from an ordinary user.
- **Low:** minor information disclosure such as whether an account exists, and missing hardening with a concrete but small impact.

Lower the rating by one level when the attack needs a non-default configuration.

## Please do not report
- Issues that need `tolgee.authentication.enabled=false`. That is a single-user mode with no access control by design.
- Actions a server administrator can perform.
- Vulnerable dependency versions without a path from untrusted input in Tolgee.
- Missing headers, rate limits or best practices without a demonstrated impact, and resource use that needs a large volume of requests.

One report per root cause: several endpoints or formats with the same missing check in shared code are one report that lists them.
