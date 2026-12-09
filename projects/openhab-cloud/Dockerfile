# syntax=docker/dockerfile:1
# openHAB Cloud: the TypeScript/Node.js service behind myopenhab.org. Built and unit-tested the way its CI
# (.github/workflows/test.yml) does: install, tsc, then mocha over tests/mocha/unit. The image also carries MongoDB 6
# and Redis, as deployment/docker-compose uses, so the whole service and tests/integration can run offline.
FROM node:24-bookworm AS node

# The official MongoDB 6 image (Ubuntu, amd64 and arm64), with Node 24 copied in from the official Node image.
FROM mongo:6
ENV DEBIAN_FRONTEND=noninteractive \
    CI=true
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git procps redis-server build-essential python3 \
    && rm -rf /var/lib/apt/lists/*
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx \
    && node --version && npm --version

# Scanner contract: the checkout lives inside the image at /src.
COPY . /src
WORKDIR /src

RUN npm config set loglevel error && npm ci --no-audit --no-fund
RUN npm run build && mkdir -p logs

# Unit tests mock MongoDB and Redis. A failing test should not abort the build.
RUN npm test || echo "WARNING: npm test reported failures"

# Starts Redis, MongoDB and the app on 127.0.0.1:3000 with docker/config.ci.json, and seeds the fixtures that
# tests/integration expects. Then: SERVER_URL=http://127.0.0.1:3000 npm run test:integration
COPY --chmod=755 <<'EOF' /usr/local/bin/openhab-cloud-stack
#!/bin/sh
set -e
cd /src
mkdir -p /var/lib/openhab-cloud-mongo logs
pgrep -x redis-server >/dev/null || redis-server --daemonize yes --bind 127.0.0.1 --logfile /var/log/redis.log
pgrep -x mongod >/dev/null || mongod --fork --bind_ip 127.0.0.1 --dbpath /var/lib/openhab-cloud-mongo \
  --logpath /var/log/mongod.log --wiredTigerCacheSizeGB 0.5
npx tsx tests/integration/seed-database.ts
if ! curl -fs http://127.0.0.1:3000/health >/dev/null; then
  NODE_ENV=test CONFIG_PATH=./docker/config.ci.json nohup npm start >/var/log/openhab-cloud.log 2>&1 &
  i=0
  until curl -fs http://127.0.0.1:3000/health >/dev/null || [ $i -ge 60 ]; do i=$((i + 1)); sleep 1; done
fi
curl -fs http://127.0.0.1:3000/health >/dev/null || { tail -n 50 /var/log/openhab-cloud.log; exit 1; }
echo "openHAB Cloud is up on http://127.0.0.1:3000 (log: /var/log/openhab-cloud.log)"
echo "Integration tests: SERVER_URL=http://127.0.0.1:3000 npm run test:integration"
EOF
