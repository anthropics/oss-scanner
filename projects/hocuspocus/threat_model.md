# Threat model

## What this project does and where untrusted input enters

Hocuspocus is a collaboration backend for Yjs documents. It is a pnpm monorepo of TypeScript packages published to npm as `@hocuspocus/*`: a WebSocket server, extensions for persistence (SQLite, S3, a generic database driver), horizontal scaling (Redis), webhooks, throttling and logging, a client provider for browsers and Node.js, React bindings, a document transformer, and a CLI.

The server is a network service. Applications run it on the public internet, and browsers connect to it over WebSocket. Hocuspocus is a library: the application supplies the hooks that decide who may connect (`onAuthenticate`, `onConnect`), where documents are stored, and what each user may do. A typical deployment holds many documents for many users and tenants in one process. Treat every connected client as a possible attacker, including one that has a valid token for one document and wants access to another. Untrusted input enters through:

- **WebSocket connections and the HTTP upgrade request**: URL, query parameters and headers (`packages/server/src/Server.ts`, `ClientConnection.ts`, `util/getParameters.ts`).
- **The binary message protocol**: every frame a client sends is decoded by the server (`IncomingMessage.ts`, `MessageReceiver.ts`, `Connection.ts`), including the document name and routing key (`packages/common/src/routingKey.ts`), the message type, and the payload. Message types are Sync, Awareness, Auth, QueryAwareness, SyncReply, Stateless, BroadcastStateless, Close and SyncStatus.
- **Authentication messages**: the token and the handling of messages that arrive before authentication finishes (`packages/common/src/auth.ts`, the unauthenticated queue and its limits in `ClientConnection.ts`).
- **Yjs updates and awareness states** from clients, applied to shared documents and broadcast to other clients (`Document.ts`, `Connection.ts`).
- **Document names** chosen by clients and used as keys in storage: SQLite rows (`packages/extension-sqlite`), S3 object keys (`packages/extension-s3`), Redis keys, channels and locks (`packages/extension-redis`).
- **Redis pub/sub messages** from other instances (`packages/extension-redis`). Redis itself is trusted infrastructure, but the content of messages relayed through it comes from clients.
- **Proxy headers** used to identify clients: `x-real-ip` and `x-forwarded-for` (`packages/extension-throttle`).
- **Webhook requests and responses**: outgoing requests signed with HMAC-SHA256, and the response body used as document content (`packages/extension-webhook`).
- **Server messages received by the provider**: a client connected to a malicious or compromised server (`packages/provider`, `packages/provider-react`).
- **Stored documents and JSON** converted between Yjs and ProseMirror or Tiptap formats (`packages/transformer`).

What we want to hear about:

- **Authentication bypass**: reading, writing or receiving broadcasts for a document before `onAuthenticate` has succeeded, or after it has failed. This includes race conditions between the Auth message and other messages, queued messages that are processed without authentication, and multiplexed documents on one socket where authentication for one document grants access to another.
- **Authorisation bypass**: a connection marked `readOnly` that manages to change the document, a client that gains access to a different document or session than the one it authenticated for (routing key or session confusion), and stateless or awareness messages delivered to connections that should not receive them.
- **Cross-document and cross-tenant leaks**: document content, awareness state or context from one document or connection reaching another.
- **Hook bypass**: a message path that skips `beforeHandleMessage`, `beforeSync`, `beforeHandleAwareness`, `onAuthenticate`, `onConnect` or `onTokenSync`, where the application relies on that hook for access control.
- **Denial of service by a remote client**: a crash of the process (uncaught exception or unhandled rejection reachable from a network message), an unbounded memory or CPU cost from a small input, connection or document leaks that never get cleaned up, and ways around the unauthenticated queue limits (`maxUnauthenticatedQueueSize`, `maxUnauthenticatedQueueMessages`) or the connection timeouts. Report these both before and after authentication, and say which.
- **Storage injection**: document names or other client data that reach SQL, S3 keys, Redis commands or file paths in a way that reads or writes outside the intended document.
- **Redis extension**: one instance or client causing another instance to load, overwrite, lose or leak a document; lock handling that lets two instances store conflicting state.
- **Webhook extension**: signature that can be forged or is compared unsafely, requests sent without a signature when a secret is set, server-side request forgery reachable by a client, and unsafe handling of the response.
- **Throttle extension**: ways for a client to evade bans or to get another client's address banned.
- **Persistence and data integrity**: a client that makes a document permanently unloadable or causes stored state to be lost or replaced with another document's state.
- **Provider**: a malicious server that executes code in the client, reads data it should not, or makes the client leak its token to another origin.
- **Prototype pollution** from messages, awareness states, stateless payloads or JSON.

## Components that matter most / least

Most important, in this order:

1. `packages/server` and `packages/common`: the message protocol, authentication, connection and document lifecycle.
2. `packages/extension-redis`.
3. `packages/extension-database`, `packages/extension-sqlite`, `packages/extension-s3`.
4. `packages/extension-webhook` and `packages/extension-throttle`.
5. `packages/provider` and `packages/provider-react`.
6. `packages/transformer`.

In scope but less important:

- `packages/extension-logger`: report log injection only if it has a concrete impact.
- `packages/cli`: a tool for starting a local server. It has no authentication by design. Report only code execution or file access from its arguments or from network input.

Out of scope:

- `playground/`: example backends and a demo frontend. They are not published. Use them to reproduce findings, but do not report bugs in the examples themselves, including examples that accept any token.
- `tests/`, `.github/`, and other tooling and configuration, except a flaw that could compromise a published package (for example, in the publish workflow).
- Third-party dependencies, including Yjs, lib0, crossws, ws, ioredis, better-sqlite3, the AWS SDK and the Tiptap packages. Report a dependency bug only if Hocuspocus's own use of the dependency makes it exploitable, and say so.
- Tiptap Collab (the hosted service) and the documentation website. They are not in this repository.

## How to exercise it

The image has the checkout at `/src` with every package built (`packages/*/dist`) and all dependencies installed. Node.js 22, pnpm and Redis are installed. No network is needed; everything runs on `127.0.0.1`.

- **Start Redis first** for the tests and for anything that uses the Redis extension: `redis-server --save "" --appendonly no --daemonize yes`. The tests expect it on `127.0.0.1:6379` (`REDIS_HOST` and `REDIS_PORT` override this).
- **Tests**: ava, in `tests/<package>/<name>.ts`, running the TypeScript sources directly. Run all with `pnpm test`, or one file with `pnpm exec ava tests/server/onAuthenticate.ts`. A few tests depend on timing and can fail under load; rerun the single file before treating a failure as real.
- **Writing a reproducer**: the simplest reproducer is a new ava test under `tests/server/` or the matching package folder. Helpers in `tests/utils/` start a server on a random port (`newHocuspocus`) and connect clients (`newHocuspocusProvider`, `newHocuspocusProviderWebsocket`). For protocol-level attacks, open a raw WebSocket with the `ws` package and send hand-built frames; `packages/server/src/IncomingMessage.ts` and `packages/provider/src/OutgoingMessages/` show the encoding.
- **Running a server**: `node packages/cli/src/index.js --port 1234 --sqlite` starts a real server with SQLite persistence. The example backends in `playground/backend/src/` (default, express, koa, hono, redis, webhook, s3) start with `pnpm -C playground/backend start src/default.ts`.
- **After changing source**: tests use the sources, so no rebuild is needed for them. Rebuild `dist/` with `pnpm build:packages`.

## How you rate severity

Rate a finding for an application that implements `onAuthenticate` correctly and uses extensions as documented, with default options unless the report says otherwise.

- **Critical**: code execution on the server from network input. Reading or changing documents without authenticating when the application requires authentication. Reading or changing another document or tenant's data with a valid token for a different document, in `packages/server` or `packages/common` with default options.
- **High**: the cross-document or authentication issues above when they need an extension (Redis, database, S3, SQLite, webhook) or a non-default but documented option. A `readOnly` connection that can write. Storage injection that reaches other documents' data. Webhook signature forgery. Server-side request forgery controlled by a client. A single unauthenticated client that crashes the server process or makes it unusable for everyone. Permanent loss or corruption of stored documents caused by a client. Code execution in a client from a malicious server.
- **Medium**: denial of service that needs an authenticated client, or that affects only the attacker's own document. Resource leaks that need sustained effort to matter. Evading or abusing the throttle extension. Leaks of awareness state or metadata, not document content, across documents. Prototype pollution without a demonstrated impact.
- **Low**: issues that need an unusual configuration, a trusted party (the operator, Redis, the storage backend) to misbehave, or have little practical impact. Log injection. Hardening suggestions.

A finding without a working reproducer is at most medium.

## Anything to leave alone

- **Missing authentication by default.** A server with no `onAuthenticate` hook accepts everyone. That is documented behaviour, and the application's choice. The same applies to the CLI and the playground examples.
- **Application hooks.** Do not report what happens when the application's own hooks are wrong: for example, an `onAuthenticate` that accepts any token, or a hook that trusts client-supplied context.
- **Collaborators editing the document.** An authenticated client with write access changing, deleting or bloating the shared document is the product working as designed. Yjs has no per-field permissions. Report it only when it breaks something beyond that document.
- **Awareness is not authenticated per field.** A client with access to a document can set any awareness state, including another user's name or colour.
- **Trusted infrastructure.** Redis, the SQLite file, the S3 bucket and the webhook endpoint are controlled by the operator. An attacker who already controls one of them is out of scope.
- **Transport security.** TLS, origin checks, rate limiting at the proxy and network exposure are the deployment's responsibility. Do not report the absence of TLS or of an origin check as a finding by itself.
- **Proxy headers.** The throttle extension reads `x-real-ip` and `x-forwarded-for` because it is meant to run behind a trusted proxy. Spoofing them when the server is exposed directly is a deployment issue.
- **Volumetric attacks.** Denial of service that only works by sending a very large amount of traffic or opening a very large number of connections is not a finding.
- **Dependency advisories** with no reachable path through Hocuspocus, and findings in development-only dependencies.
- **Typing, linting and code quality** issues with no security impact.
