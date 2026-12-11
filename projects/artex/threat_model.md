# Threat model — ARTEX

## What this project does and where untrusted input enters

ARTEX is a self-hosted, LLM-driven autonomous penetration testing platform. A planner
agent decomposes scan goals into intents; worker agents execute real tools (nmap, nuclei,
httpx, katana, ffuf, dalfox, sqlmap) against user-specified targets. A MITM proxy records
all HTTP traffic for the session.

Untrusted input enters at multiple layers:
- **HTTP responses from scan targets** — parsed by the proxy and fed to agents as evidence
- **Tool output** (nmap XML, nuclei/httpx/katana JSON) — parsed and stored in PostgreSQL
- **LLM-generated intents and commands** — the planner produces shell commands that the
  worker executes
- **REST API** — authenticated but operator-controlled; receives target specs, credentials,
  and configuration

## Components that matter most / least

**High priority:**
- The agent/planner loop — LLM output is used to construct shell commands; prompt injection
  via target-controlled HTTP content could cause the agent to run attacker-chosen commands
  inside the worker container
- The MITM proxy — parses arbitrary TLS traffic; malformed TLS or HTTP could cause crashes
  or memory corruption
- PostgreSQL interaction — tool output is stored and later retrieved; SQL injection in ORM
  calls or raw queries is in scope
- The REST API — authentication bypass, IDOR, or privilege escalation between scan sessions

**Lower priority:**
- The Next.js web UI (frontend rendering logic, CSP bypasses)
- Worker container build infrastructure (Dockerfile.worker, Dockerfile.egress-proxy)
- The MCP/REA sidecar (Dockerfile.mcp-rea)

## How to exercise it

- `/usr/local/bin/artex` is the main binary; it serves the API on `:8787` and the proxy on
  `:8788`. It requires a PostgreSQL instance and prints a one-time setup token in its logs.
- The REST API under `/api/v1/` accepts JSON; the OpenAPI spec (if present in `docs/`) or
  the route definitions in `server/` describe all endpoints.
- The agent loop can be triggered by creating a scan session and posting intents via the API.

## How you rate severity

- **Critical**: RCE on the ARTEX host, authentication bypass allowing access to another
  user's scan data, prompt injection that causes the agent to exfiltrate credentials or pivot
  outside its intended target scope
- **High**: SQL injection, stored XSS leading to session hijack, SSRF reaching internal
  services, path traversal reading arbitrary files on the host
- **Medium**: Reflected XSS, information disclosure of scan results to unauthenticated users,
  DoS of the proxy or API
- **Low**: Minor information leakage, missing security headers, rate-limiting gaps

## Anything to leave alone

- Do not attempt to scan any external host or IP address; the scanner runs without network
  access after the Docker build stage.
- The LLM API key fields in configuration are intentionally sensitive and should not be
  logged — findings about key exposure in logs are in scope, but do not use a real key.
- The `Dockerfile.runner`, `Dockerfile.worker`, and `Dockerfile.egress-proxy` images are
  not built in this enrollment; focus on the main `artex` binary and the packages it imports.
