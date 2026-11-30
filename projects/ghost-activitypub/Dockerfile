# syntax=docker/dockerfile:1

# Build environment for Anthropic's OSS Scanner (https://red.anthropic.com/oss-scanner/).
# The scanner builds this file with the repository root as the build context and
# network access, then audits the resulting image with no network. Everything the
# scanner needs to build, run and test ActivityPub must therefore be fetched here.
#
# Local check, from the root of this repository: tools/check ghost-activitypub

FROM docker.io/migrate/migrate:v4.20.1 AS migrate

FROM node:26.13.1-bookworm

# MySQL 8.4 LTS, as in docker-compose.yml, and Redis for the Fedify KV store.
RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates gnupg redis-server && \
    curl -fsSL https://repo.mysql.com/RPM-GPG-KEY-mysql-2025 | gpg --dearmor -o /usr/share/keyrings/mysql.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/mysql.gpg] http://repo.mysql.com/apt/debian bookworm mysql-8.4-lts" \
      > /etc/apt/sources.list.d/mysql.list && \
    apt-get update && \
    echo "mysql-community-server mysql-community-server/root-pass password root" | debconf-set-selections && \
    echo "mysql-community-server mysql-community-server/re-root-pass password root" | debconf-set-selections && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends mysql-server && \
    rm -rf /var/lib/apt/lists/* && \
    printf '[mysqld]\nbind-address=127.0.0.1\nmax-connections=1000\ndisable-log-bin\n' > /etc/mysql/conf.d/activitypub.cnf

# golang-migrate, which applies migrate/migrations in development and production.
COPY --from=migrate /usr/local/bin/migrate /usr/local/bin/migrate

# `start-services` starts MySQL and Redis in the background and waits for both.
RUN printf '%s\n' \
      '#!/bin/sh' \
      'mkdir -p /var/run/mysqld && chown mysql:mysql /var/run/mysqld' \
      '(mysqld --user=mysql >/var/log/mysqld.log 2>&1 &)' \
      '(redis-server --daemonize yes --bind 127.0.0.1 >/dev/null)' \
      'for i in $(seq 60); do mysqladmin -uroot -proot ping --silent 2>/dev/null && redis-cli ping >/dev/null 2>&1 && exit 0; sleep 1; done' \
      'echo "MySQL or Redis did not start; see /var/log/mysqld.log" >&2; exit 1' \
      > /usr/local/bin/start-services && \
    chmod +x /usr/local/bin/start-services

# Scanner contract: the checkout lives inside the image at /src.
COPY . /src
WORKDIR /src

# Install pnpm at the version packageManager names, then every dependency.
RUN npm install --global --ignore-scripts "$(node -p "require('./package.json').packageManager")" && \
    pnpm install --frozen-lockfile --ignore-scripts && \
    pnpm build

# Create the database the tests clone their schema from, and apply every migration.
RUN start-services && \
    mysql -uroot -proot -e "CREATE DATABASE activitypub; CREATE USER 'ghost'@'%' IDENTIFIED BY 'password'; GRANT ALL ON *.* TO 'ghost'@'%';" && \
    migrate -path /src/migrate/migrations -database "mysql://ghost:password@tcp(127.0.0.1:3306)/activitypub" up && \
    mysqladmin -uroot -proot shutdown

# Connection settings the unit and integration tests read, as in docker-compose.yml.
ENV MYSQL_HOST=127.0.0.1 \
    MYSQL_PORT=3306 \
    MYSQL_USER=root \
    MYSQL_PASSWORD=root \
    MYSQL_DATABASE=activitypub \
    REDIS_HOST=127.0.0.1 \
    REDIS_PORT=6379 \
    LOCAL_STORAGE_PATH=/src/content \
    NODE_ENV=testing

# Check the image: types and unit tests. A failure is reported but does not fail the build.
RUN (pnpm _test:types && pnpm exec vitest run --dir src --reporter=dot '.unit.test.ts') || \
    echo "WARNING: type check or unit tests reported failures"
