# Serverless Devs CLI

Serverless Devs (`@serverless-devs/s`) runs on developer machines and CI runners.
It reads project configuration and uses selected components and cloud credentials
to manage serverless applications. Users rely on it to keep credentials private,
use the selected account and environment, and preserve the integrity of deployment
configuration. Components and custom actions may intentionally execute code with
the invoking user's permissions.

This enrolment covers the CLI in this repository. Cloud providers, live services
and separately maintained components are outside its scope. Use only disposable
local data and synthetic credentials. Do not contact external services, deploy
resources or use real cloud accounts.

## Offline checks

The Dockerfile builds the CLI and daemon in `/src/lib`. From `/src`, run the
following checks with an empty home directory. The tests use local fixtures.

```sh
export HOME="$(mktemp -d)"
node bin/s -v
npm test -- --runInBand --runTestsByPath __tests__/config.test.ts __tests__/secret.test.ts
```

The full integration suite expects cloud configuration or remote components.
