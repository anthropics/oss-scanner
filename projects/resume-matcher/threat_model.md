# Threat model

## What this project does and where untrusted input enters

Resume Matcher is a self-hosted web app that tailors a resume to a job description with a local or hosted LLM, and exports it as a PDF. One person runs it for themself.

- `apps/backend` is a FastAPI server on port 8000. It stores data in SQLite (or PostgreSQL) under `apps/backend/data/`.
- `apps/frontend` is a Next.js app on port 3000. It proxies `/api/*` to the backend.
- The app has no user accounts and no authentication. This is by design. The backend binds to `127.0.0.1` by default, and a host guard rejects requests addressed to a hostname the app does not serve.

Treat these as untrusted:

- **Uploaded files.** Resumes as PDF or DOCX (4 MB limit) and resume photos. They are parsed with MarkItDown, pdfminer.six, python-docx and Pillow.
- **Job descriptions.** The user pastes them from third-party sites, so an attacker can write their text.
- **Model output.** Every response from the configured LLM. It is parsed as JSON, stored, and rendered as HTML in the app and in the PDF.
- **Web pages the user visits while the app runs.** They can send cross-origin requests to `localhost:8000` and `localhost:3000`, or try DNS rebinding.
- **The configured model server.** A provider base URL typed into Settings, and whatever that server returns.
- **Other machines on the network**, when the user publishes the app with `BIND_ADDRESS=0.0.0.0`. The setup guide documents this as for a trusted private network only.
- **Arguments from a calling agent** to the CLI and MCP server (`apps/backend/app/mcp_server/`).

## Components that matter most / least

Most important:

- Provider API keys: `app/crypto.py`, `app/config_store.py` and `app/routers/config.py`. Keys are encrypted at rest with a secret in `data/.secret_key`. A saved key must only be sent to the endpoint it was saved for.
- The host guard and CORS: `app/host_guard.py` and `app/main.py`.
- Upload and parsing: `app/routers/resumes.py`, `app/services/parser.py` and `app/services/resume_photo.py`.
- HTML from users and models: `apps/frontend/components/resume/safe-html.tsx` and `apps/frontend/lib/utils/html-sanitizer.ts`, which allow only `strong`, `em`, `u` and `a`.
- The PDF renderer: `app/pdf.py` drives Chromium against the frontend's `/print/*` pages. A print page may only load resources from the origin being rendered.
- The ChatGPT sign-in flow: `app/routers/chatgpt.py` and the `/auth/callback` route.
- Log redaction: `app/redaction.py`. Credentials and resume content must stay out of logs and error responses.
- `POST /api/v1/config/reset`, which deletes the user's data.

Lower priority, still in scope: `apps/backend/e2e_monitor/` and `apps/backend/tests/evals/`, which are maintainer tooling.

Out of scope: bugs inside third-party dependencies that this app's code does not reach, and the `docs/` and `assets/` folders.

## How to exercise it

The checkout is at `/src`, with both apps installed and the frontend built.

- Backend tests: `cd /src/apps/backend && python -m pytest -q tests/unit`. `tests/integration` drives the real routers in process, and mocks model calls with respx, so no provider is needed.
- Backend server: `cd /src/apps/backend && python -m uvicorn app.main:app --port 8000`. The live API schema is at `/docs`.
- Frontend: `cd /src/apps/frontend && npm run start` serves the production build on `127.0.0.1:3000`. `npm run test` runs Vitest.
- No model provider is reachable offline. Set `LLM_PROVIDER=openai_compatible` and point its base URL at a stub server on loopback to drive the tailoring routes with responses you control.
- Tests that show the intended boundaries: `tests/integration/test_host_guard.py`, `tests/integration/test_config_key_endpoint_binding.py`, `tests/integration/test_pdf_browser_security.py`, `tests/integration/test_upload_api.py`, `tests/unit/test_crypto.py` and `tests/unit/test_log_redaction.py`.

## How you rate severity

The default attacker is remote and unauthenticated: a web page the user visits, or content inside a resume file, a job description or a model response. The app runs with default settings.

- **Critical:** that attacker runs code on the user's machine, or reads the stored provider API keys or `data/.secret_key`.
- **High:** that attacker does any of the following.
  - Reads, changes or deletes the user's resumes and personal data.
  - Makes the backend send a stored API key to a server it was not saved for.
  - Makes the backend or the PDF renderer request another origin or an internal address (SSRF).
  - Gets script running in the app's origin (stored or reflected XSS), because that script can call the whole API.
  - Reads or writes files outside the data directory through an upload or an export.
- **Medium:** any of the above that needs a non-default setting (such as publishing the app on the network) or several deliberate steps from the user. Also a crafted file that hangs or crashes the server past the upload limits, and credentials or resume content written to logs or error responses.
- **Low:** hardening gaps with no demonstrated impact, and issues only the local user can trigger against themself.

Prompt injection through a resume, a job description or a model response is a vulnerability when it crosses a boundary: it leaks keys or personal data, injects HTML or links into the app or the PDF, or triggers an action through the CLI or MCP tools. Injection that only changes the wording of generated text is not.

## Anything to leave alone

- The missing authentication, on its own. A client on the same machine, or on a network the user chose to publish the app to, can call the API. This is documented.
- `LOG_LLM=DEBUG` logging API keys. The setup guide warns about it.
- Vulnerabilities in a dependency with no path through this app's code.
