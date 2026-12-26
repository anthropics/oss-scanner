# Threat model

## What this project does

parse-stack-next is a Ruby client SDK for Parse Server, published as a gem. Applications use it in two ways:

- **Trusted backend.** The process holds the Parse master key, which bypasses access control by design. Rails apps, workers and webhook receivers typically run this way.
- **Unprivileged client.** The process has no master key and acts through a user's session token.

Over REST, Parse Server enforces ACLs, class-level permissions (CLP) and `protectedFields`. The SDK must send the credential the caller chose and no stronger one.

On direct MongoDB reads (`Parse::MongoDB`, `results_direct`, Atlas Search, vector and hybrid search) Parse Server is not involved. There the SDK is the enforcement point for every scoped, non-master read. The contract is in `docs/mongodb_direct_guide.md`, section "Security".

## Where untrusted input enters

- **Webhook requests**: `lib/parse/webhooks.rb`, `lib/parse/webhooks/`. HTTP from the network, authenticated by the webhook key and an optional HMAC signature.
- **MCP and agent requests**: `lib/parse/agent.rb`, `lib/parse/agent/`. JSON-RPC over HTTP, and tool arguments chosen by a language model. Treat the model as attacker-controlled, because stored data can contain prompt injection.
- **Query values, regexes and attribute hashes** that an application passes from its own users: `lib/parse/query.rb`, `lib/parse/query/`, `lib/parse/model/`.
- **URLs that the SDK fetches or registers**: `Parse::File`, embedding image and video sources, local embedding endpoints, webhook registration.
- **Stored data and server responses**: object fields, file URLs, LiveQuery events, cached values in Redis.

Application code, model declarations, configuration and environment variables are trusted. So are Parse Server and MongoDB as services, although the field values they return may have been written by an attacker.

## Components that matter most

1. Scope enforcement on direct reads: `acl_scope.rb`, `clp_scope.rb`, `pipeline_security.rb`, `lookup_rewriter.rb`, `mongodb.rb`, `atlas_search.rb`, `vector_search.rb`, `retrieval.rb`.
2. Choice of credential: `client.rb`, `client/authentication.rb`, `client/batch.rb`, `query.rb`. This includes `Parse.with_session`, `Parse.without_master_key`, `Parse.client_mode`, and behavior across threads and fibers.
3. The agent and MCP layer: class, field, tenant and permission limits, approval gates, sub-agent narrowing, session ownership.
4. Webhook authentication, replay protection, and `payload.master?`.
5. Caches that could return one principal's data or authority to another: `client/caching.rb`, `cache/`.
6. URL validation and SSRF protection, session and MFA handling, and redaction of credentials in logs and `#inspect`.

Lower priority: `lib/parse/graphql`, `lib/parse/stack/generators`, `bin/`.

Out of scope: `scripts/`, `examples/`, `test/`, `config/`, and the credentials in them, which are public test values. Vulnerabilities in Parse Server, MongoDB or a dependency belong to those projects, unless the SDK uses them unsafely.

## How to exercise it

Run `parse-stack-services start` first. It starts MongoDB, Redis and a real Parse Server on localhost. The Dockerfile's header lists the test commands.

- `test/lib/parse/*_integration_test.rb` run against the live server and are good starting points for a reproducer. `test/test_helper_integration.rb` and `test/support/test_server.rb` contain the connection settings.
- `test/lib/parse/client_*_integration_test.rb` cover the unprivileged client.
- Atlas Search and vector search have no live backend in this image. Unit tests and `test/snapshots/` cover the pipelines they build.

A strong report demonstrates the issue through the public API, against the live server where possible, and states which credential the process held and which scope the caller requested.

## How we rate severity

**Critical**
- Code execution in the host application from untrusted input, in a default or documented configuration.
- An unauthenticated remote caller gaining master-key authority, for example through the webhook or MCP endpoint.

**High**
- A scoped or unprivileged read or write that runs with master-key authority, or returns rows, classes or fields the scope does not permit.
- An agent or MCP caller escaping its class, field, tenant, permission or approval limits, or using another principal's session.
- Webhook authentication or signature bypass on a configured endpoint.
- Disclosure of the master key, session tokens, password hashes or MFA secrets to someone not entitled to them.
- Operator injection through an API documented as accepting untrusted values.
- SSRF that reaches internal or cloud metadata addresses past the built-in checks.

**Medium**
- The issues above when they need a non-default option, a race that is hard to win, or an attacker who already has substantial access.
- Boolean or timing oracles that reveal protected values.
- Credentials written to logs despite redaction.
- Denial of service of the host process, or a costly database query, from a small untrusted input.

**Low**
- Missing hardening with no demonstrated impact, and disclosure of non-sensitive metadata such as class names.

Lower the rating by one level when the issue needs write access to the application's Redis or MongoDB.

## Documented behavior

The following is intended. A way to reach it without the opt-in described is a valid finding.

- A client configured with a master key uses it by default, and master-key reads skip ACL, CLP and `protectedFields`.
- An agent built with no session token or ACL scope runs with the client's authority, which is the master key on a backend.
- `Parse::MongoDB.find` returns raw documents without access control outside `Parse.with_session` and `Parse.without_master_key`. Direct MongoDB writes skip access control and triggers.
- Aggregation pipelines are built by trusted code. `$lookup`, `$graphLookup` and `$unionWith` are allowed in them. This does not apply to pipelines supplied through the agent.
- `Parse.without_master_key` guards against accidental use of the master key. It is not a sandbox for hostile Ruby code in the same process.
- `Parse::Webhooks.allow_unauthenticated` and the `allow_insecure` and private-URL options turn off the checks they name, for local development.
- ACL helper methods on objects, such as `readable_by?`, are advisory.
