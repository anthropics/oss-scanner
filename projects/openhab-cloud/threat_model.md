# Threat model

## What this project does

openHAB Cloud is the service behind myopenhab.org. It lets people reach their home openHAB server from the internet without opening ports. A home openHAB server (an "instance") keeps a Socket.IO connection open to the cloud. The cloud relays HTTP and WebSocket requests from browsers, the openHAB mobile apps and third-party services down that connection, and relays the responses back. It also sends push notifications, issues OAuth2 tokens to services such as Alexa, Google Assistant and IFTTT, and proxies inbound webhooks to instances, including the `/.well-known` OAuth metadata that MCP clients use to find an instance's own MCP server.

It is a shared service with many tenants. Each account is bound to one instance, identified by a UUID and authenticated by a secret. An account has users with the role `master` or `user`. Staff are the site operators. Anyone can register, so an attacker can always get an ordinary account of their own.

## Who is untrusted

- Anonymous internet clients: anything on the main host, the proxy hosts (`proxyHost`, `browserProxyHost`, `remote.<host>`) and `/api/hooks/<uuid>`.
- Any registered user, toward every other account.
- `user`-role members of an account, toward that account's `master`-only actions.
- openHAB instances. The instance owner controls everything the instance sends: the Socket.IO handshake (`uuid`, `secret`, `openhabversion` headers), every socket event (`responseHeader`, `responseContentBinary`, `responseFinished`, `responseError`, `websocket`, `websocketClose`, `notification`, `broadcastnotification`, `lognotification`, `webhook:register`, `webhook:remove`), and all response headers and bodies. Treat an instance as hostile toward the cloud and toward other accounts.
- OAuth2 clients and anyone who can steer a user's browser through the authorize flow.

Staff are trusted. The host, MongoDB, Redis, the configuration file and the other openHAB Cloud nodes are trusted.

## What must hold

1. Tenant isolation. No request, response, WebSocket frame, notification, item state, event, device registration, webhook or OAuth grant may cross from one account or instance to another. This is the property that matters most.
2. Only the holder of an instance's secret can connect as that UUID. A connection must not be able to take over, or answer requests meant for, another instance.
3. Proxied requests must not carry the credentials a client used with the cloud (session cookie, Basic credentials, bearer tokens) to an instance. Webhook requests are the one place `Authorization` is forwarded, because there the caller sets it for openHAB.
4. OAuth2: redirect URI checks, client authentication, code and token binding to the right user and client, scope enforcement, and single use of codes.
5. Web sessions: login, registration, email verification, password reset, invitations, account and item deletion, CSRF protection (`csrf-sync`), and the `master` and staff checks in `src/routes/middleware.ts`.

## Where the code is

- `src/socket/`: instance connections, auth and Redis connection locks (`socket-server.ts`, `connection-manager.ts`), request and WebSocket relay (`proxy-handler.ts`, `request-tracker.ts`, `websocket-tracker.ts`).
- `src/routes/index.ts`: the full route table, the vhost proxy, the webhook proxy and the path-based proxy routes (`/rest`, `/basicui`, `/ws`, ...). `src/routes/middleware.ts` has the auth guards, the instance and webhook lookups, and `ensureServer`, which forwards a request or WebSocket upgrade to the cloud node that holds the instance's connection.
- `src/middleware/`: Passport strategies (`auth.middleware.ts`) and vhost detection (`vhost.ts`).
- `src/controllers/`: OAuth2 (`oauth2.controller.ts`), IFTTT, API, account, staff and the other web pages. `views/` holds the EJS templates.
- `src/services/` and `src/models/`: business logic and the Mongoose models. `src/lib/` covers push (FCM, APNs), mail and Redis.

## How to exercise it

- `npm test` runs the mocha unit tests in `tests/mocha/unit/`. They mock MongoDB and Redis.
- `openhab-cloud-stack` starts Redis, MongoDB and the app on `http://127.0.0.1:3000` with `docker/config.ci.json`, and seeds the fixtures in `tests/integration/seed-database.ts`: users at each role, instances with known UUIDs and secrets, and an OAuth2 client. Then run `SERVER_URL=http://127.0.0.1:3000 npm run test:integration`.
- `tests/integration/clients/openhab-client.ts` acts as an openHAB instance over Socket.IO, and is the easiest way to play a hostile instance. `web-client.ts` and `api-client.ts` act as a browser and a REST client.
- The config's hostnames are `openhab-cloud.test` (main site), `proxy.openhab-cloud.test` and `connect.openhab-cloud.test` (vhost proxies). Set the `Host` header to reach the vhost paths.

## How we rate severity

Registration is open, so a cross-account issue that needs only an ordinary account rates the same as one that needs no account.

- Critical: reaching or controlling another account's instance, connecting as another instance, taking over another account, reading another account's data or OAuth tokens, or running code on the cloud server.
- High: a single request or socket event that crashes or hangs the service (every connected home goes offline); disconnecting or blocking another account's instance on demand; stored XSS on the main site that runs in another account's session; theft of a session or OAuth token that needs one click from the victim; cloud credentials leaking to an instance.
- Medium: escalation inside one account (`user` to `master`); reflected XSS; CSRF on a state-changing action.
- Low: missing security headers, verbose errors, missing rate limits with no shown path to account takeover, and leaks of data that is not sensitive.

## Not vulnerabilities

- Content an instance serves to users of its own account runs under the cloud's origin. That is the design. It is a vulnerability only if it reaches users of another account, or the cloud's own session cookie.
- Bugs in openHAB itself (openhab-core, or the openHAB Cloud Connector add-on in openhab-addons) belong to those projects, unless the cloud makes them reachable.
- Test fixtures, sample configs and secrets in `docker/`, `tests/` and `deployment/` are not production credentials.
- Anything that needs staff access or control of the host, MongoDB, Redis or the config file.
- Denial of service by raw volume. Bugs in dependencies that our code does not reach.
