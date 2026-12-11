# Threat model

## What this project does and where untrusted input enters
IntraCherche is an on-premises document search engine. It indexes files from network shares
(PDF, Office, OpenDocument, email, text), so **file contents are untrusted input** (parsers, OCR,
text extraction). Authenticated users send search queries, filters and questions over HTTPS to a
Spring Boot REST API; those are untrusted too. Users authenticate against Active Directory (LDAPS)
or OpenID Connect.

## Components that matter most / least
Most: access control (results must be filtered by the user's file rights, and re-checked when a
document is opened), authentication and sessions, file parsing and OCR, the Solr query layer
(query injection, filter bypass), the admin panel and configuration editors, the Sherlock
question-answering path (prompt injection from document text must never widen access).
Less: the installation scripts (run once by an administrator as root). Out of scope: the bundled
third-party models and libraries (report those upstream).

## How to exercise it
`src/main/java` is the backend, `src/ui-vue` the front end, `ner-service`, `ocr-service`,
`embedding-service`, `reranker-service` are small FastAPI services bound to localhost.
Tests are under `src/test`.

## How you rate severity
Any way for a user to see, count or infer the existence of a document they have no right to read
is high or critical. Authentication or session bypass, remote code execution, and path traversal
in file access are critical. Stored or reflected XSS is high. Denial of service by a crafted
document is medium.

## Anything to leave alone
Findings that need an already-compromised server or administrator account, and weaknesses in
third-party software we only depend on.
