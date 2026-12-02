# Threat model: loopback-server

## What this project does and where untrusted input enters

Loopback is an inbox where people answer their coding agents. This repository is its server: the API contract, the
core that stores asks (Cloudflare Durable Objects), the shared edge (REST, WebSocket and MCP over HTTP), and a client.
All of these are untrusted input:

- every HTTP request, header, path and query the edge receives, with or without a credential;
- everything an agent sends through MCP: titles, markdown, choices, code, diffs, diagrams, file names, uploads;
- everything another person in the same workspace sends: replies, comments, diagram edits, room frames;
- uploaded bytes, and the WebSocket frames of the inbox's feed and of a thread's room.

## Components that matter most

- `packages/server/src/edge`: the gates (shared tokens, JWT), paths, limits, uploads, WebSocket tickets, MCP.
- `packages/server/src/core`: who may read, answer or share an ask; keeping people and workspaces apart; erasure.
- `packages/contract`: validation of every message, and the limits on its size.
- `packages/client` matters less. `scripts/` and `tools/` run only on a maintainer's machine.

## Security goals

- A person reads and answers only the asks they own or that are shared with them, within what the share allows.
- An agent's credential can never answer its own ask, share it, or change a group.
- One workspace's data is never reachable from another.
- A store's ref, an ask's id and a workspace's id in an address are routing hints, never credentials.
- An upload address is used once, expires, and takes one type and a bounded size.
- Logs hold no token and nothing a person or an agent wrote.

## How to exercise it

`pnpm test` runs everything offline, in Node and in the Workers runtime (workerd). To build: `pnpm generate`, then
`pnpm build`. On 2 CPUs, a few tests of live rooms may fail for want of time.

## How we rate severity

- **Critical:** without an account, read or change another person's asks, replies or files, or act as them.
- **High:** cross from one workspace or person to another with an account; let an agent's credential answer an
  ask or do what only the person may; run script in the inbox from what an agent or another person wrote; leak a
  credential.
- **Medium:** make the inbox contact an address an agent chose; stop the service for other people with few
  requests; read metadata (names, counts, titles) across people or workspaces.
- **Low:** faults that need the account owner's own cooperation, or a missing hardening step with no exploit.
- A report needs a reproduction to be rated above medium.

## Leave alone

- Another Worker on the same Cloudflare account can bind the core and name any caller. That is the design: whoever can
  deploy to the account is trusted.
- Faults in Cloudflare's platform, or in a deployment's own sign-in service.
