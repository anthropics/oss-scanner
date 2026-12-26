# 2S-UI security expectations

2S-UI is a self-hosted sing-box management panel. It started from s-ui,
but has its own Vue operator interface, subscriber dashboard and multi-node
management. A single Go executable embeds both web applications. Operators
may deploy the panel behind a reverse proxy and manage several nodes.

## Intended boundaries

- Only authorized operators may change server configuration, administer
  accounts, or read credentials. Operator sessions must respect the configured
  authentication policy and credential changes. Subscriber access does not
  confer operator privileges.
- A subscription is private to its holder. It grants access only to the
  associated client's permitted configuration and usage, never another
  client's data. Disabled or expired clients must respect the configured
  access and quota policy.
- A cluster manager is deliberately trusted to manage the nodes that the
  operator enrolled. Synchronization is scoped to the managed group. Local
  users on a node must remain independent of that group.
- Treat credentials, subscription links, node tokens, private keys, backups
  and notification secrets as confidential. Diagnostics and reports must
  redact them. External data and integrations do not inherit operator rights.

## Scope and evidence

Use only the local checkout and synthetic data. Exclude live deployments,
public services, real credentials, and unrelated upstream software. Distinguish
documented, intentional operator actions from changes made without authority.
State which boundary is affected, the required role and settings, the expected
behavior, and the impact on users. Keep reliability issues separate from
security issues unless there is a demonstrated security impact. Please include
a regression test for a proposed fix when practical.

## Offline checks

The image uses the Linux CI build tags, excluding optional Cronet support.
Run from /src with the image's BUILD_TAGS. The frontend build checks types
and builds both applications. There is no separate npm test script.

    go test -count=1 -buildvcs=false -tags "$BUILD_TAGS" -ldflags="-checklinkname=0" ./...
    (cd frontend && npm run build)
