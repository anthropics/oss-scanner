# Threat model — Vesper

## 1. What the project is and where untrusted input enters

Vesper is a local-first LLM serving and agent stack:

- **`src/bin/vesper-api.rs`** — a Rust/Axum HTTP API exposing OpenAI-compatible `/v1/chat/completions`, Anthropic-compatible `/v1/messages`, a `/v1/responses` proxy mode (`VESPER_BACKEND=openai`), a server-side tool-calling loop `/v1/agent`, multi-agent orchestration `/v1/orchestrate` (`parallel` / `pipeline` / `debate` / `supervisor`), direct tool execution `/v1/tools` + `/v1/tools/call`, a MySQL-backed knowledge base (`/v1/knowledge/*`), and the `/knowledge` management page. It is localhost-bound by default (`VESPER_BIND`).
- **`src/tools.rs`** — the server-side tool registry: `calc` (hand-written recursive-descent parser), `now`, `call_agent` / `call_agents` (Anthropic Messages API via the official `anthropic` Rust SDK), and sandboxed file tools `list_files` / `read_file` / `write_file` scoped to `VESPER_WORKSPACE` (1 MiB per file).
- **`src/orchestrate.rs`** — the multi-agent router; sub-agent replies and planner output (JSON plans) are parsed and fed into later prompts.
- **`src/knowledge.rs`** — knowledge ingestion: local files under `VESPER_INGEST_ROOT`, and webpages fetched over HTTP(S) with an SSRF guard (public-address validation, redirect limit, 1 MiB cap, optional `VESPER_INGEST_ALLOW_PRIVATE_URLS`), charset decoding, HTML-to-text, Markdown heading-aware chunking, and MySQL storage/search.
- **`src/bin/vesper-mcp.rs`** — a stdio MCP (JSON-RPC 2.0) server that proxies MCP clients to the Vesper HTTP API.
- **`training/inference_worker.py`** — a Python child process spoken to over stdin/stdout JSON lines; loads `Qwen/Qwen2.5-Coder-1.5B-Instruct` + a LoRA adapter (`trust_remote_code=True`) and renders the Qwen chat template with tools. **`training/*.py`** also contains LoRA training/eval scripts.

### Trust boundaries

- **HTTP clients** — unauthenticated by default because the API is meant for localhost. Endpoints that change state or spend money: `/v1/knowledge/ingest` (requires `Authorization: Bearer $VESPER_INGEST_TOKEN`), `/v1/tools/call` and `/v1/agent` (execute tools including `write_file` and paid `call_agent`), `/v1/orchestrate` (spends API credits), `/v1/responses` proxy (Bearer `VESPER_CODEX_TOKEN`). Check for missing auth checks, token comparison, and CORS behaviour.
- **Ingested content** — untrusted web pages and documents become RAG context and training text. Prompt injection through knowledge-base content that makes the local model call tools (`write_file`, `call_agent`) inside `/v1/agent` is in scope.
- **Web fetching (SSRF)** — `fetch_web_source` validates resolved addresses and pins them with `.resolve()`; look for bypasses (IPv6, DNS rebinding across redirects, alternate IP encodings, `VESPER_INGEST_ALLOW_PRIVATE_URLS` handling, redirect limits, decompression/size limits).
- **Local file access** — ingest paths constrained to `VESPER_INGEST_ROOT`; file tools constrained to `VESPER_WORKSPACE`. Look for path traversal, symlink escapes, TOCTOU, and limit bypasses.
- **Model output** — the local 1.5B model's raw text is parsed as tool calls (`parse_tool_calls`: `<tool_call>` blocks, bare JSON, fenced JSON). Malformed or adversarial model output must never run unintended tools or crash the server.
- **Outbound services** — Anthropic Messages API (via SDK env vars), OpenAI Responses proxy, MySQL knowledge store, Hugging Face (`trust_remote_code=True`) during training/inference. Secrets: `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `VESPER_INGEST_TOKEN`, `VESPER_CODEX_TOKEN`, `mysql-url.local`.
- **`/knowledge` web page and landing HTML** — user/imported titles and content are rendered in the browser; stored XSS there matters if the page is exposed beyond localhost.

## 2. Components that matter most / least

Most important:

1. `src/knowledge.rs` — SSRF guard, ingestion path confinement, HTML extraction, chunking/limits.
2. `src/tools.rs` — file-tool sandboxing, `calc` parser bounds, `call_agent(s)` validation and credential handling.
3. `src/bin/vesper-api.rs` — auth on ingest/proxy, request validation and size limits, tool-call parsing, `/v1/agent` and `/v1/orchestrate` execution, `/knowledge` page.
4. `src/orchestrate.rs` — validation of agents/tasks, planner JSON parsing, error propagation.
5. `src/bin/vesper-mcp.rs` — JSON-RPC validation, argument forwarding, resource URIs.
6. `training/inference_worker.py` — message normalisation/template rendering, generation loop.

Lower priority: training scripts' hyperparameters, the Candle smoke-test binary (`src/main.rs`), sample data, docs.

## 3. How to exercise it

Everything is pre-fetched in the image and runs offline:

- Rust: `cd /src && cargo build --locked --bins` and `cargo test --locked` (unit tests cover knowledge chunking/SSRF validation, tool sandbox, orchestration strategies, MCP server against a mock HTTP API, and API helpers). The single `#[ignore]`d `call_agent_live_*` test needs an API key/network.
- Python: `python3 -m unittest training/test_inference_worker.py` (no model weights are downloaded). Model-loading scripts are not runnable offline; review them statically.
- No MySQL server or model weights are installed; knowledge-store logic is exercised through unit tests, and the live server can be started with mocked/skip backends as needed.

## 4. How to rate severity

- **Critical**: SSRF reaching internal services/metadata through webpage ingestion; sandbox escape (writing/reading outside `VESPER_WORKSPACE` or `VESPER_INGEST_ROOT`); auth bypass on `/v1/knowledge/ingest`; RCE (including via unsafe deserialization, command construction, or model loading paths controlled by a remote party); leaking API keys to an attacker.
- **High**: stored XSS on `/knowledge`; deployment-relevant missing auth or validation on endpoints that execute tools or spend credits when exposed beyond localhost; unbounded memory/CPU from a small remote request; SQL injection in knowledge storage/search.
- **Medium**: DoS/resource exhaustion in the `calc` parser or chunker; prompt-injection chains with realistic impact given the default localhost-only posture; information disclosure of local files or config when a sandbox boundary holds only partially.
- **Low**: hardening gaps with no concrete attacker path.

Do not report the documented localhost-only development defaults (`mysql-url.local`, sample tokens in README) without a realistic exposure path.

## 5. Anything to leave alone

- Unit-test fakes/mocks and generated fixtures (`data/*.jsonl`, `data/eval_*.json`), README/usage docs, and training-data quality or model accuracy issues.
- Third-party crate code under the Cargo registry; report dependency issues only when Vesper's usage makes them exploitable.
- Style, lint, formatting, and missing hardening headers with no demonstrated impact.
