# Threat model

## What this project does and where untrusted input enters

The F13 Parser is one microservice of F13, an open-source AI assistant used by public administrations in
Germany. It turns uploaded documents (PDF, DOCX, ODT, PPTX, ODP, XLSX, ODS, CSV, TSV, HTML, XHTML, Markdown,
TXT, JSON, and scanned pages via OCR) into cleaned text and chunks. Other F13 services (knowledge base
ingestion, summary, chat with documents) send it the files that end users upload.

It is a FastAPI application (`main.py`, `src/`) with three routes: `GET /health`, `POST /parse/file` and
`POST /parse/string`.

The service has no authentication of its own. This is by design: it is deployed inside a cluster network
behind the F13 Core gateway, which authenticates users with Keycloak. The file content, however, comes from
end users and must be treated as hostile. Untrusted input therefore is:

- the bytes of the uploaded file (`/parse/file`), including malformed, oversized and deliberately crafted
  documents and archives (DOCX, ODT, PPTX and XLSX are ZIP containers);
- the client-supplied file name and content type of the upload;
- the form fields of both routes (language selection, OCR and table options, chunk sizes, output format);
- the text sent to `/parse/string`.

The defects we want found:

- code execution, memory corruption or an out-of-bounds read in a worker caused by a crafted document;
- a file name or archive member that makes the service read or write outside its temporary directory
  (`src/utils/file_validation.py`, `src/parsing_job.py`);
- a document that makes the service fetch a URL or read a local file (external entities, remote images,
  linked resources): the service must never make outbound requests while parsing;
- content of one request appearing in the answer or the logs of another request (workers are reused
  between jobs; `src/workers/`);
- a request that escapes the limits meant to contain it: the runtime budget, the address-space limit of a
  worker, the bounds on running and queued jobs (`src/admission.py`, `src/workers/pool.py`), so that one
  request takes the service down or keeps a worker busy forever;
- document content (text, file names, prompts) written to the logs; the project's rule is that logs never
  contain user content;
- injection through form fields, for example a language code or option that reaches a file path, a
  command line or the engine's configuration unvalidated.

## Components that matter most / least

- Most: `src/parsing_job.py`, `src/workers/` (supervisor, worker processes, the protocol between them),
  `src/utils/file_validation.py`, `src/admission.py`, `src/endpoints.py`, `src/models/api_input.py`.
- Also in scope: `src/engines/` (the adapter around the extraction engine), `src/chunker.py`,
  `src/chunking/`, `src/text_cleaning.py`.
- The extraction engine `xberg`, Tesseract, libheif and libaom are third-party. A defect in them is in scope
  when it can be reached through this service's API with a crafted upload; say in the report that the root
  cause is upstream and name the library and version. A defect that cannot be reached through the API is
  out of scope here.
- Out of scope: `helm/`, `docker-compose*.yml`, `docs/`, `.gitlab-ci*`, `tests/`, and the development
  tooling in the `dev` dependency group.

## How to exercise it

- The virtual environment is `/opt/venv` and is on `PATH`. Work in `/src`.
- Start the service: `python main.py` (listens on port 8000; `GET /health` answers when it is ready, the
  workers need a few seconds to warm up).
- Parse a file: `curl -F file=@tests/data/pdf-testfile.pdf http://localhost:8000/parse/file`.
- `tests/data/` holds one small sample per supported format. `tests/endpoints/` shows every option of both
  routes; `tests/unittests/` covers admission, the worker pool, file validation and chunking.
- Run the tests with `pytest` (everything runs offline). `docs/openapi.json` describes the API.
- Configuration is `configs/general.yml`; the available settings are the fields of `Settings` in
  `src/models/general.py`.

## How you rate severity

- Critical: code execution in the service or a worker from a crafted upload or request; writing files
  outside the temporary directory.
- High: reading files of the container or making outbound requests because of document content; memory
  corruption in a worker that a crafted upload triggers reliably; content of one request disclosed to
  another.
- Medium: a single request that takes the whole service down or blocks it beyond its runtime budget, or
  that bypasses the bounds on running and queued jobs; user content written to logs.
- Low: a crash of one worker that the supervisor replaces as designed, with no effect on other requests;
  resource use that stays within the configured budget; missing hardening without a demonstrated effect.

## Anything to leave alone

- Do not report the absence of authentication, authorisation, rate limiting per user or TLS on the routes.
  The service is internal; the gateway in front of it provides them.
- Do not report that `/`, `/docs` and the OpenAPI document are reachable without login, for the same reason.
- Do not report that a large or slow document uses CPU and memory up to the configured budget and is then
  answered with an error. That is the intended behaviour. Report it only if the budget does not hold.
- Do not report parsing quality (wrong reading order, missed tables, OCR errors). These are documented in
  `docs/limitations.md` and are not security defects.
- Do not report outdated dependencies without a way to reach the defect through this service.
