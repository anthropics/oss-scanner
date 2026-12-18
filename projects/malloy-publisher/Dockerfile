# Malloy Publisher (https://github.com/malloydata/publisher), a Bun and TypeScript monorepo: the server
# (packages/server), its React console (packages/app) and a generated API client (packages/sdk). Built the way the
# repository's own build does it: `bun install` from the committed bun.lock, then `bun run build`, which builds the SDK,
# the app and the server bundle and bakes the DuckDB extensions the server loads at run time into ~/.duckdb, so DuckDB
# connections and the tests work without the network.
FROM oven/bun:1.4.4
ENV DEBIAN_FRONTEND=noninteractive \
    CI=true \
    HUSKY=0 \
    DO_NOT_TRACK=1
# Java (default-jre-headless) runs openapi-generator, which generates the SDK's API client during the build.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git unzip python3 build-essential default-jre-headless \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Every workspace's dependencies, dev dependencies included, from the committed lockfile.
RUN bun install --frozen-lockfile

# SDK, app and server bundle, then the DuckDB extension bake (strict, so an extension that fails to download fails the
# build instead of leaving the offline audit without it). openapi-generator downloads its JAR on its first run here.
RUN NODE_OPTIONS='--max-old-space-size=4096' DUCKDB_BAKE_STRICT=1 bun run build

# A smoke check, not the suite: two spec files that show the image works, the authorize bypass header's handling and
# the DuckDB lockdown (which runs DuckDB with the baked extensions). A failing test must not abort the build. The full
# unit suite (`bun run test:unit`) and the component tests (`bun run test:component`) also run offline in this image,
# but take too long for the build; the integration tests need external databases.
RUN cd packages/server && (NODE_ENV=test bun test --timeout 100000 \
      src/authorize_bypass_header.spec.ts src/service/duckdb_lockdown.spec.ts \
    || echo "WARNING: server smoke tests reported failures")
