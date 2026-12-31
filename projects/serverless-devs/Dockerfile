FROM node:22-bookworm-slim

WORKDIR /src
COPY . /src

# The lockfile references two registries. Fetch the locked packages from npm.
# build:ci runs the bundler without the prebuild hook that reinstalls dependencies.
RUN npm ci --include=dev --ignore-scripts --no-audit --no-fund \
        --registry=https://registry.npmjs.org --replace-registry-host=always \
    && npm run build:ci \
    && test -s lib/index.js \
    && test -s lib/daemon/lib.js
