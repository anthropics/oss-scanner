# Corsair (https://github.com/corsairdev/corsair), a pnpm and Turborepo monorepo. The core library (packages/corsair),
# the CLI and the MCP server are built and their jest tests run; plugins, docs/, www/ and demo/ are installed but
# not built. Everything is installed from the committed pnpm-lock.yaml
# before the network is removed.
FROM node:22-bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    CI=true \
    SKIP_INSTALL_SIMPLE_GIT_HOOKS=1 \
    TURBO_TELEMETRY_DISABLED=1 \
    DO_NOT_TRACK=1 \
    SKIP_PG_TESTS=1
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git python3 build-essential \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# pnpm at the version `packageManager` pins in package.json.
RUN npm install --global "$(node -p "require('./package.json').packageManager")"

RUN pnpm install --frozen-lockfile

# Build the core library, the CLI and the MCP server (with the adapters the MCP server uses). The ~700 plugin
# packages under packages/<plugin>/ stay as TypeScript source: building all of them takes longer than the scanner allows.
RUN pnpm turbo build --filter=corsair... --filter=@corsair-dev/cli... --filter=@corsair-dev/mcp...

# Unit tests (jest) for the same packages. Postgres-backed tests are skipped: there is no database in the image.
# --continue runs every package's tests after one fails; a failing test must not abort the build.
RUN pnpm turbo test --continue --concurrency=2 --filter=corsair --filter=@corsair-dev/cli --filter=@corsair-dev/mcp \
      -- --maxWorkers=4 \
    || echo "WARNING: unit tests reported failures"
