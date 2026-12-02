# syntax=docker/dockerfile:1

# Build environment for Anthropic's OSS Scanner (https://red.anthropic.com/oss-scanner/).
# The scanner builds this file with the repository root as the build context and
# network access, then audits the resulting image with no network. Everything the
# scanner needs to build, run and test Ghost must therefore be fetched here.
#
# Local check, from the root of this repository: tools/check ghost

ARG NODE_VERSION=22.23.5
FROM node:${NODE_VERSION}-bookworm

# The full (non-slim) image ships python3, make and g++ for any native module
# without a matching prebuilt binary.
RUN apt-get update && \
    apt-get install -y --no-install-recommends git ca-certificates gnupg sqlite3 && \
    rm -rf /var/lib/apt/lists/*

# Ghost's integration and e2e suites run against MySQL (root/root on
# 127.0.0.1:3306, as in CI). Install the 8.4 LTS server that `pnpm dev` uses, with
# its data directory initialised, and start it with `start-mysql`.
RUN curl -fsSL https://repo.mysql.com/RPM-GPG-KEY-mysql-2025 | gpg --dearmor -o /usr/share/keyrings/mysql.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/mysql.gpg] http://repo.mysql.com/apt/debian bookworm mysql-8.4-lts" \
      > /etc/apt/sources.list.d/mysql.list && \
    apt-get update && \
    echo "mysql-community-server mysql-community-server/root-pass password root" | debconf-set-selections && \
    echo "mysql-community-server mysql-community-server/re-root-pass password root" | debconf-set-selections && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends mysql-server && \
    rm -rf /var/lib/apt/lists/* && \
    printf '[mysqld]\nbind-address=127.0.0.1\nmax-connections=1000\ndisable-log-bin\ninnodb-flush-log-at-trx-commit=0\n' \
      > /etc/mysql/conf.d/ghost.cnf && \
    printf '#!/bin/sh\n# Start MySQL in the background and wait until it accepts connections.\nmkdir -p /var/run/mysqld && chown mysql:mysql /var/run/mysqld\n(mysqld --user=mysql >/var/log/mysqld.log 2>&1 &)\nfor i in $(seq 60); do mysqladmin -uroot -proot ping --silent 2>/dev/null && exit 0; sleep 1; done\necho "MySQL did not start; see /var/log/mysqld.log" >&2; exit 1\n' \
      > /usr/local/bin/start-mysql && \
    chmod +x /usr/local/bin/start-mysql

ENV NX_DAEMON=false \
    NX_NO_CLOUD=true \
    NX_NATIVE_COMMAND_RUNNER=false \
    pnpm_config_enable_global_virtual_store=false

RUN corepack enable

# Scanner contract: the checkout lives inside the image at /src.
COPY . /src
WORKDIR /src

# The default themes are git submodules, which the scanner's checkout does not
# include. Ghost renders the public site with them and the tests load them.
RUN rm -rf ghost/content/themes/casper ghost/content/themes/source && \
    git clone --depth 1 https://github.com/TryGhost/Casper.git ghost/content/themes/casper && \
    git clone --depth 1 https://github.com/TryGhost/Source.git ghost/content/themes/source

# Install the whole workspace with dev dependencies, so the test suites run offline.
# --no-runtime: the base image already runs the Node version devEngines pins.
RUN pnpm install --frozen-lockfile --no-runtime

# Build Ghost Core's workspace dependencies and frontend assets, then Admin.
# Ghost Core itself runs from its TypeScript sources, as in development and the
# test suites; `build:tsc` would write release .js files beside them.
RUN pnpm --filter "ghost^..." -r run build && \
    pnpm nx run ghost:build:assets && \
    pnpm nx run @tryghost/admin:build

# Smoke-test the image with the fast Ghost Core unit suite. A failure is reported
# but does not fail the build.
RUN cd ghost && (pnpm test:unit || echo "WARNING: Ghost Core unit tests reported failures")
