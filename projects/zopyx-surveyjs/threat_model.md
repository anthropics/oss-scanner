# Threat model — zopyx.surveyjs (Privacy Forms Studio)

zopyx.surveyjs is a Plone 6 add-on for building, publishing, validating,
storing and exporting surveys and forms. It is deployed as part of a Plone 6.2
site, normally on the public Internet, and it is the part of that site which
accepts input from anonymous visitors.

Repository: https://github.com/zopyx/zopyx.surveyjs
Documentation: https://docs.privacyforms.studio
In-repo security notes: `SECURITY.md`, `docs/security.rst`,
`docs/global-options.rst`, `docs/survey-options.rst`,
`SUBMISSION_VALIDATION_REQUIREMENTS.md`.

## What this project does and where untrusted input enters

Two different populations send us untrusted input, with very different
privileges:

**Anonymous respondents (no session, no account).** They reach a published form
through the Plone site or through an embedded widget on a third-party page and
touch these endpoints:

- `@@get-form-json` — serves the active form schema; enforces the survey's
  access mode (`public`, `trusted`, `trusted-tokens`).
- `@@save-poll` — the single submission endpoint. Carries `pollResult` (a JSON
  string of answers), `auth_token` (an HMAC-signed JWT issued at form load),
  and optionally an origin header plus an embed token for Direct DOM embedding.
  This is the narrowest and most important input boundary in the project.
- `@@save-form-json`, `@@upload-version`, `@@ai-upload` — accept *form
  definitions* and uploaded documents, but require `cmf.ModifyPortalContent`;
  the form schema they store is then executed by the browser renderer, so a
  schema is semi-trusted input even though the transport is authenticated.

**Authenticated editors and managers.** They reach the results, export, version,
AI, chatbot and template endpoints. They are trusted to manage surveys, not
trusted with the site's secrets: an editor may not escalate to Manager, read
other users' data, reach internal network services, or exfiltrate the AI
provider key.

Where the untrusted input lands after the boundary: the submission payload is
normalised, optionally re-validated by an external SurveyJS validator binary,
rate-limited, persisted as content in the ZODB, rendered into the results UI and
exports (CSV, XLSX, DOCX, XML, JSON, HTML, PDF), sent to subscribers, mailed, and
forwarded to a per-survey configured POST endpoint.

## Components that matter most / least

**Highest value**

- `browser/survey_actions.py` (`@@save-poll`) and `security.py` — token issuance
  and verification, access modes, origin checks, replay rejection.
- `data_validation/` — the payload normalisation and the validator wrapper
  (`validate_data.py`, `deno_build.py`, `validate.mjs`); it is the only
  server-side schema check and it runs on attacker-controlled data.
- `ssrf.py` plus the POST-endpoint and AI-provider code paths — everything that
  makes the server originate an outbound HTTP request.
- `ratelimit.py`, `kv.py` — admission control and the token/replay caches. These
  must fail closed; a cache outage must not become an open door.
- `audit.py`, `subscribers.py` — audit trail redaction and subscriber fan-out
  (mail, POST actions) after a submission is accepted.
- `browser/survey_results.py`, `browser/*download*`, `fillable_pdf.py`,
  `pdf_generator.pt` — reading and rendering other people's submissions; export
  writers process attacker-influenced strings.
- `chatbot/`, `browser/ai.py`, `llm_models.py` — prompt handling, model
  selection, and protection of the configured provider credentials.
- `browser/embed_direct.py`, `browser/embed_security.py` — origin allowlists,
  embed token signing and CORS.
- `permissions.py`, `permissions.zcml`, `configure.zcml` — the least-privilege
  mapping of views to `zope2.View` / `cmf.ModifyPortalContent` /
  `cmf.ManagePortal`. A view registered with a role that is too weak is a
  finding in its own right.

**Lower value**

- `demo_profile.py`, `setuphandlers.py`, `profiles/`, `upgrades.py` — install
  and migration code; interesting when it grants permissions, otherwise noise.
- `converters/`, `schema/` — pure data transformation, largely Plone-free and
  heavily unit-tested.
- `browser/static/`, `distributions/` — vendored SurveyJS, jsPDF, Quill and
  similar browser bundles. Third-party code, see "Anything to leave alone".
- `playwright-tests/`, `loadtest/`, `docs/`, `scripts/` — not shipped to
  production sites.

## Trust boundaries to keep in mind

- The browser renders whatever form schema an editor stored, and the schema is
  JSON that includes HTML (SurveyJS `html` questions, calculated values,
  expressions, choices text). Stored-XSS-through-schema is in scope: an editor
  is trusted to build forms, not to run script against respondents or against
  site managers who preview a form.
- The submission payload is attacker-controlled JSON. Anything that later
  interpolates it into HTML, a CSV cell, an XLSX cell, a DOCX/XML document or a
  PDF template must escape or constrain it — formula injection in CSV/XLSX
  counts.
- Outbound requests (POST actions, AI provider, chatbot, document conversion)
  cross from the Plone server into the internal network. Internal addresses,
  link-local/metadata endpoints (`169.254.169.254`) and redirect chains to them
  are the reference class for SSRF findings.
- The Plone process stores the authenticity-token HMAC secret, the embed
  signing key and the AI API key. None of these may appear in a log, an error
  page, an export, a report or an API response, and none may be reachable by an
  unauthenticated request.
- Submissions are personal data. Reading them requires `cmf.ModifyPortalContent`;
  an editor of survey A must not read survey B's submissions.

## How to exercise it

The image is built and its dependency set installed; the network is gone by the
time you look at it, so everything below runs offline.

- Full Plone suite (472 tests, DB-container tests self-skip without Docker):
  `cd /src && TZ=UTC bin/test -s zopyx.surveyjs`
- Plone-free subset (converters, schema, validator wrapper):
  `bin/zopepy -m pytest src/zopyx/surveyjs/converters/tests \
      src/zopyx/surveyjs/schema/tests \
      src/zopyx/surveyjs/data_validation/tests`
  (no pytest options: `bin/zopepy` is a zc.recipe.egg wrapper that parses its
  own flags and rejects anything it does not know)
- `bin/zopepy` is a buildout interpreter with the full egg set; use it rather
  than the bare `.venv/bin/python` when you need Plone or Zope.
- The suite creates its own Plone sites via `plone.app.testing`
  (`src/zopyx/surveyjs/testing.py` sets up a site with the add-on installed);
  there is no running instance and no demo content. Write a test or a
  `plone.app.testing` browser layer to exercise a view — the existing
  `src/zopyx/surveyjs/tests/` package shows the pattern.
- A form definition to submit against, and the validator fixtures, are checked
  in as `src/zopyx/surveyjs/data_validation/{survey.json,data-valid.json,data-invalid.json}`.
  The external validator binary is built during the image build
  (`data_validation/validate-linux` plus `.sha256` and build manifest, compiled
  from `validate.mjs` with the pinned Deno 2.9.5). It is a Deno bundle that
  parses attacker-controlled submissions, so it is part of the attack surface:
  `validate.mjs`, its npm `survey-core` dependency and the JSON handling around
  it are in scope. If you rebuild it, `--targets current` is the invocation.

## How you rate severity

- **Critical** — unauthenticated remote code execution; unauthenticated read or
  modification of submissions or site secrets; authentication bypass of
  `cmf.ManagePortal`-only views; SSRF that reaches cloud metadata credentials;
  stored XSS that runs for anonymous respondents or for site administrators.
- **High** — stored XSS limited to editors; SQL/NoSQL/command injection with a
  proven path; arbitrary file write/read; SSRF to internal services without
  credential exposure; authenticity-token forgery, replay or bypass that defeats
  the spam/cross-site control; access-control flaws that let an authenticated
  editor act outside their permissions or read another survey's data.
- **Medium** — CSRF on a state-changing editor action that does not by itself
  escalate privileges; denial of service that needs authenticated access;
  formula injection in CSV/XLSX export; open redirect; weakness that only
  matters when a non-default insecure option is enabled; information disclosure
  of non-secret data (paths, versions, submission counts).
- **Low** — hardening gaps without a demonstrated exploit: missing security
  headers, verbose errors, timing differences with no practical impact,
  missing rate limit on an authenticated endpoint.
- **DoS on the anonymous submission path** is at least medium: it must be
  demonstrated to bypass the configured payload limit (the per-survey
  "Max size payload", HTTP 413) or the per-client submission rate limiter
  (HTTP 429). Anything the rate limiter already answers with 429 is not a
  finding.
- A report that only says "an editor can store a hostile schema" is not
  sufficient by itself: state the security property that breaks (whose browser
  runs the script, whose data is read) and the trust level the attacker needs.
- Findings in third-party dependencies are only in scope when the add-on's own
  code is what makes the known-vulnerable path reachable. Say which call site
  reaches it.

## Anything to leave alone

- Vendored third-party browser bundles (`browser/static/`, `distributions/`:
  SurveyJS, jsPDF, Quill, Tabulator and their ilk). Report a vulnerability in
  those libraries to their upstream projects; only report here if our own code
  feeds them attacker input in a way that turns the upstream issue into a
  concrete exploit.
- The demo profile, the Playwright suite and the load-test harness: not deployed.
- The intentional design of the validator download/build path
  (`deno_build.py`): it fetches Deno at runtime by design when no binary is
  present. Note it, do not report it as an SSRF or supply-chain finding by
  itself; a report needs to show that attacker-controlled input selects the
  download location or the executed binary.
- Plone, Zope and Python themselves: report those upstream.
- Insecure configurations that the documented defaults already warn about
  (`submission_rate_limit_trust_proxy` behind a proxy that does not append
  `X-Forwarded-For`, `post_endpoint_validation_mode: public`,
  `log_ip_addresses: on`, no authenticity-token secret set) — mention as
  hardening, not as a vulnerability.
