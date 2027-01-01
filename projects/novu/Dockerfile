# Builds the Novu community (MIT) monorepo for the OSS Scanner.
#
# The scanner builds this with the novuhq/novu checkout as the build context. Network access is
# available only during this build, so everything the agent needs offline is installed here:
# Node 24 + pnpm 11 (versions pinned in package.json), every workspace dependency, MongoDB and
# Redis (the API, worker and ws services need both to start and for e2e tests).
#
# The private enterprise submodule (.source -> novuhq/packages-enterprise) is NOT available, so
# enterprise/packages/* stay empty and the community edition is built, as for self-hosted releases.

FROM node:24.24.0-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    NX_DAEMON=false \
    NX_NO_CLOUD=true \
    NX_SKIP_NX_CACHE=false \
    HUSKY=0 \
    CI=true \
    NODE_OPTIONS=--max_old_space_size=6144

# MongoDB 8 and Redis, so the services can run with no network. MongoDB ships the server for Debian
# bookworm on amd64 only, so arm64 builds (e.g. tools/check on Apple Silicon) use its Ubuntu jammy repo.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl gnupg git python3 build-essential redis-server \
    && curl -fsSL https://pgp.mongodb.com/server-8.0.asc \
       | gpg --dearmor -o /usr/share/keyrings/mongodb-server-8.0.gpg \
    && if [ "$(dpkg --print-architecture)" = "amd64" ]; then \
         repo="http://repo.mongodb.org/apt/debian bookworm/mongodb-org/8.0 main"; \
       else \
         repo="http://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/8.0 multiverse"; \
       fi \
    && echo "deb [signed-by=/usr/share/keyrings/mongodb-server-8.0.gpg] $repo" \
       > /etc/apt/sources.list.d/mongodb-org-8.0.list \
    && apt-get update && apt-get install -y --no-install-recommends mongodb-org-server mongodb-mongosh \
    && rm -rf /var/lib/apt/lists/* \
    && mkdir -p /data/db

# pnpm version from package.json "packageManager".
RUN npm --no-update-notifier --no-fund --global install pnpm@11.28.2 && pnpm --version

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Install every workspace dependency (dev deps included, so tests and tooling work offline).
RUN pnpm install --frozen-lockfile

# Seed apps/{api,worker,ws}/src/.env and apps/dashboard/.env from the examples (random encryption key).
RUN node scripts/setup-env-files.js

# Build the backend services and the libraries/packages they depend on (nx builds ^deps first).
RUN pnpm nx run-many --target=build --parallel=2 \
      --projects=@novu/api-service,@novu/worker,@novu/ws,@novu/webhook,@novu/inbound-mail,@novu/framework,@novu/js

# Smoke check that MongoDB and Redis start and the API unit tests run. Failures do not abort the build.
RUN (mongod --fork --logpath /tmp/mongod.log --dbpath /data/db \
      && redis-server --daemonize yes \
      && cd apps/api \
      && timeout 1200 pnpm exec cross-env NODE_ENV=test mocha --timeout 15000 \
           --require @novu/testing/swc-register --exit 'src/**/*.spec.ts' ) \
    || echo "WARNING: API unit tests reported failures"; \
    (mongod --shutdown --dbpath /data/db || true); (redis-cli shutdown nosave || true)

# Helper to bring up the data stores in the offline scan environment:
#   /usr/local/bin/novu-services   (starts mongod + redis in the background)
RUN printf '%s\n' '#!/bin/sh' \
      'mongod --fork --logpath /tmp/mongod.log --dbpath /data/db' \
      'redis-server --daemonize yes' > /usr/local/bin/novu-services \
    && chmod +x /usr/local/bin/novu-services
