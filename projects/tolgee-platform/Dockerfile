# syntax=docker/dockerfile:1
# Tolgee platform: Kotlin/Spring Boot backend (JDK 25) and React webapp (Node 22).
# The result can run the app and the backend tests offline:
#   tolgee-start                                          app on http://localhost:8080 (admin / admin)
#   tolgee-test :data:test --tests 'io.tolgee.unit.*'     Gradle, offline, with a local PostgreSQL
FROM node:22-bookworm-slim AS node

FROM eclipse-temurin:25-jdk-noble
ENV DEBIAN_FRONTEND=noninteractive LANG=C.UTF-8
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git unzip postgresql-16 \
    && rm -rf /var/lib/apt/lists/*
COPY --from=node /usr/local/ /usr/local/

# Throwaway local database. The tests normally start PostgreSQL 16 through Docker, which the scanner does not have.
RUN printf '%s\n' 'max_connections = 500' 'fsync = off' 'synchronous_commit = off' 'full_page_writes = off' \
      > /etc/postgresql/16/main/conf.d/scanner.conf \
    && pg_ctlcluster 16 main start \
    && su postgres -c "psql -c \"ALTER USER postgres PASSWORD 'postgres'\" -c 'CREATE DATABASE tolgee'" \
    && pg_ctlcluster 16 main stop

COPY --chmod=0755 <<'SCRIPT' /usr/local/bin/tolgee-db
#!/bin/bash
# Starts the local PostgreSQL if it is not running.
pg_isready -q -h localhost || pg_ctlcluster 16 main start
for _ in $(seq 30); do pg_isready -q -h localhost && exit 0; sleep 1; done
echo "tolgee-db: PostgreSQL did not start, see /var/log/postgresql" >&2
exit 1
SCRIPT

COPY --chmod=0755 <<'SCRIPT' /usr/local/bin/tolgee-test
#!/bin/bash
# The tests clean the database between runs, and that only works in the one named postgres.
# Runs Gradle offline, e.g. tolgee-test :data:test --tests '*UrlSecurity*'
set -e
tolgee-db
export TOLGEE_POSTGRESAUTOSTART_ENABLED=false \
  SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:5432/postgres?reWriteBatchedInserts=true' \
  SPRING_DATASOURCE_USERNAME=postgres SPRING_DATASOURCE_PASSWORD=postgres \
  SPRING_DATASOURCE_HIKARI_MAXIMUMPOOLSIZE=100
cd /src && exec ./gradlew ${OFFLINE---offline} --console=plain "$@"
SCRIPT

COPY --chmod=0755 <<'SCRIPT' /usr/local/bin/tolgee-start
#!/bin/bash
# Starts the packaged app (API and webapp) in the background and waits until it is healthy.
set -e
tolgee-db
export TOLGEE_POSTGRESAUTOSTART_ENABLED=false \
  SPRING_DATASOURCE_URL='jdbc:postgresql://localhost:5432/tolgee' \
  SPRING_DATASOURCE_USERNAME=postgres SPRING_DATASOURCE_PASSWORD=postgres \
  TOLGEE_AUTHENTICATION_ENABLED=true TOLGEE_AUTHENTICATION_INITIALPASSWORD=admin \
  TOLGEE_AUTHENTICATION_REGISTRATIONSALLOWED=true \
  TOLGEE_TELEMETRY_ENABLED=false TOLGEE_FILESTORAGE_FSDATAPATH=/var/lib/tolgee
nohup java -Xmx2g -jar /src/build/libs/tolgee.jar > /var/log/tolgee.log 2>&1 &
for _ in $(seq 180); do curl -sf -o /dev/null http://localhost:8080/actuator/health && exit 0; sleep 1; done
echo "tolgee-start: the app did not start, see /var/log/tolgee.log" >&2
exit 1
SCRIPT

COPY . /src
WORKDIR /src

# Backend, email templates, webapp and the release jar (build/libs/tolgee.jar), then every module's test classes.
RUN ./gradlew --no-daemon --console=plain packResources testClasses

# Settings for the scan, which has less memory than the build.
RUN mkdir -p /root/.gradle && printf '%s\n' 'org.gradle.jvmargs=-Xmx2g -XX:MaxMetaspaceSize=512m' \
      'kotlin.daemon.jvmargs=-Xmx2g' 'org.gradle.workers.max=2' > /root/.gradle/gradle.properties

# Fetches what only a test or lint run resolves. A failure here does not fail the image.
RUN (OFFLINE= tolgee-test --no-daemon --continue :data:ktlintMainSourceSetCheck \
         :data:test --tests '*PropertiesFileProcessorTest' --tests '*SsrfSafeRequestFactoryProviderTest' \
         :server-app:test --tests '*ApiKeyControllerTest' \
         :ee-test:test --tests '*WebhookConfigUrlSecurityTest' \
       || echo 'WARNING: lint or smoke tests reported failures') \
    && pg_ctlcluster 16 main stop
