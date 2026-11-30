# Neuron AI threat model

## What this project does

Neuron AI is an MIT-licensed PHP framework for building AI agents and agentic workflows. Applications install it
from Packagist (`neuron-core/neuron-ai`) and use it to call LLM providers, run tools the model asks for, keep chat
history, retrieve documents (RAG), connect to MCP servers, and stream results to browsers.

The first-party code is `src/`. Tests mirror it under `tests/`. `examples/`, `docs/`, `skills/`, `upgrade/` and
`packages/streaming` (a small JavaScript client) are out of scope, as are `src/Console` (code generators the
developer runs) and `src/Evaluation` (a test harness the developer runs).

## Who is trusted

Trusted: the application developer and everything they write or configure. That includes PHP code, system prompts,
which tools an agent has and how they are configured, provider endpoints and API keys, MCP server commands and URLs,
and the stores behind persistence and chat history (database, Redis, filesystem). An attacker who can write to those
stores is out of scope.

Untrusted:

- End-user messages sent to an agent.
- Everything the model returns: text, tool names, tool arguments, structured output. Prompt injection means an
  attacker can steer it, so treat model output exactly like user input.
- Content that tools and loaders fetch: web pages, files and documents loaded for RAG, PDF and HTML input,
  responses from remote MCP servers, search results.
- HTTP request bodies that the application hands to the AG-UI and Vercel AI translators
  (`src/Agent/Frontend`) to resume an interrupted run, and thread IDs an application takes from a request.

## The guarantees that are security boundaries

A finding matters when untrusted input breaks one of these under an otherwise correct configuration:

- Filesystem toolkit scope (`src/Tools/Toolkits/FileSystem`): with a scope set, file tools must not read, write,
  edit, delete, glob or grep outside it, through `..`, symlinks or any other path trick. `BashTool`'s scope only
  fixes the working directory: the command itself reaches whatever the process can. That is documented and not a bug.
- SQL toolkits (`src/Tools/Toolkits/MySQL`, `src/Tools/Toolkits/PGSQL`): the select tools must not write, read or
  write server files, or escape their read-only transaction. The write tools write by design.
- Calculator (`src/Tools/Toolkits/Calculator`): expressions are parsed, never run as PHP.
- HTTP clients (`src/HttpClient`): a redirect to another origin is refused, so provider API keys sent in custom
  headers never reach another host.
- Human approval and tool limits (`src/Agent/Nodes`, `src/Agent/Interrupt`): a tool that requires approval must not
  run without an approve decision for that exact call; a tool's run limit must hold.
- Interruption resume (`src/Agent/Frontend`, `src/Workflow/Interrupt`): a resume payload is checked against the
  persisted request; it must not run tools, approve calls or inject results that the request did not ask for.
- Chat history and persistence stores (`src/Chat/History`, `src/Workflow/Persistence`): a thread or run ID must not
  reach outside its own file, row or key, and untrusted data must never reach `unserialize()`.
- Structured output (`src/StructuredOutput`): model JSON is mapped only onto the classes the developer declared.
- MCP (`src/MCP`): a remote server must not be able to make the client contact another origin or run commands.
- Stream adapters and channels (`src/Agent/Adapters`, `src/Workflow/Streaming`): model text must not be able to
  forge protocol frames or events in the stream sent to the browser.
- RAG loaders (`src/RAG/DataLoader`): document content must not reach a shell or PHP code.

## How to exercise it

`src/Testing` holds fakes: `FakeAIProvider` scripts the model's replies, including tool calls with any arguments, so
an attacker-controlled model is easy to reproduce offline. `FakeMcpTransport`, `FakeVectorStore` and
`FakeEmbeddingsProvider` do the same for MCP and RAG. Run a single test with
`vendor/bin/phpunit tests/Path/ToTest.php`. Tests that need Redis, MySQL, Postgres or a vector store fail in the
scan image for lack of the service; ignore those.

## How we rate severity

- Critical: code execution, or writing arbitrary files, from untrusted input under a documented-safe configuration.
  For example a filesystem scope escape that writes files, PHP execution through the calculator, or untrusted data
  reaching `unserialize()`.
- High: a broken boundary above that leaks data or performs actions. For example reading files outside the scope,
  a write through a select tool, a gated tool running without approval, an API key sent to another origin, or a
  thread ID reaching another thread's history.
- Medium: forged stream frames, a resume payload that changes what a run does without breaking approval, or input
  that makes the process exhaust memory or CPU.
- Low: hardening gaps with no demonstrated attacker path.

## Not vulnerabilities

- The model choosing to call a tool the developer gave it, with arguments inside that tool's documented contract.
  Prompt injection is not a framework bug; breaking one of the guards above is.
- Behaviour of a tool configured without its guard (no filesystem scope, `BashTool`, the SQL write tools).
- Missing authentication or authorization in the application's own endpoints: the application authorizes access to
  a thread before resuming it.
- Bugs only in dependencies under `vendor/`, unless Neuron's use of a dependency breaks a guarantee above.
- Anything that needs control of the developer's code, configuration or stores.
