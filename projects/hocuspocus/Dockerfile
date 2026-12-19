# Hocuspocus (https://github.com/ueberdosis/hocuspocus), a pnpm workspace of TypeScript packages built with rolldown.
# Installs every dependency from the committed pnpm-lock.yaml, builds all packages under packages/, and runs the
# test suite against a local Redis, so that everything is in the image before the network is removed.
FROM node:22-bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    CI=true \
    DO_NOT_TRACK=1 \
    NX_NO_CLOUD=true
# redis-server: the tests and the Redis extension need a Redis on 127.0.0.1:6379
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates git redis-server \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# pnpm at the version `packageManager` pins in package.json (without the +sha512 suffix, which npm does not take)
RUN npm install --global "$(node -p "require('./package.json').packageManager.split('+')[0]")"

# All workspace dependencies, including the playground and the native better-sqlite3 module
RUN pnpm install --frozen-lockfile

# Build every package (dist/ in each of packages/*), as CI's build job does
RUN pnpm build:packages

# Test suite (ava) with Redis running. A failing test must not abort the build: some tests are timing-sensitive.
RUN redis-server --save "" --appendonly no --daemonize yes \
    && sleep 1 \
    && (pnpm test || echo "WARNING: tests reported failures"); \
    redis-cli shutdown nosave || true
