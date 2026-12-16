# Tamga Network (https://github.com/tamga-network/tamga-network), an npm-workspaces TypeScript monorepo: the
# @tamga-network/* packages under packages/ and the reference services under apps/. This file mirrors the `test` job of
# .github/workflows/ci.yml: Node 22, `npm ci`, `npm run setup` (throw-away development PKI, schema catalogue, signed
# trust lists and sandbox fixtures, all generated locally), then the vitest suite. The packages are also compiled to
# packages/*/dist.
# Everything the tests need is installed or generated here; the test suite itself needs no network (external HTTP is
# replaced by fakes). Not built here: the documentation sites (docs/, arf/), the npm release smoke test, and the
# Solidity contracts under contracts/ (separate npm project, chain stage, not in production).
FROM node:22-bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    CI=true \
    HUSKY=0 \
    NPM_CONFIG_UPDATE_NOTIFIER=false \
    NPM_CONFIG_FUND=false \
    NPM_CONFIG_AUDIT=false \
    TAMGA_REQUIRE_FIXTURES=1
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git python3 build-essential openssl \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Dependencies from the committed package-lock.json, as CI installs them.
RUN npm ci --no-audit --no-fund

# Test prerequisites, as CI creates them: development PKI under ops/pki/ and ops/pki-sandbox/ (random keys, never used in
# production), schema catalogue (packages/schemas/dist), signed trust lists and anchor log (apps/trust-publisher/dist*).
# With TAMGA_REQUIRE_FIXTURES=1 the suite refuses to start if any of these is missing. Re-running `npm run setup` offline
# regenerates them.
RUN npm run setup

# Compile every published package to packages/*/dist (tsc project references).
RUN npm run build:packages

# Unit, integration, conformance, property/fuzz and example tests (vitest; packages/**, apps/**, conformance/**,
# examples/**, scripts/**, ops/**, network/** *.test.ts). A failing test must not abort the build.
RUN npm test || echo "WARNING: tests reported failures"
