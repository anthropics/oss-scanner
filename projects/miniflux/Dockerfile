# Scanner image for https://github.com/miniflux/v2 (main branch).
# Miniflux is a single Go binary that needs PostgreSQL. No service runs when the container starts:
# run `start-postgres` first. threat_model.md describes how to use the image.

# Not pinned, like the project's own Dockerfiles, to follow the Go version required by go.mod.
FROM docker.io/library/golang:trixie

RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      curl jq postgresql \
    && rm -rf /var/lib/apt/lists/*

RUN printf '%s\n' \
      '#!/bin/sh' \
      '# Starts PostgreSQL on 127.0.0.1:5432. Safe to run more than once.' \
      'set -e' \
      'pg_isready -q -h 127.0.0.1 || pg_ctlcluster "$(ls /etc/postgresql)" main start' \
      'timeout 60 sh -c "until pg_isready -q -h 127.0.0.1; do sleep 0.5; done"' \
      > /usr/local/bin/start-postgres \
    && printf '%s\n' \
      '#!/bin/sh' \
      'exec pg_ctlcluster "$(ls /etc/postgresql)" main stop' \
      > /usr/local/bin/stop-postgres \
    && chmod +x /usr/local/bin/start-postgres /usr/local/bin/stop-postgres

# The credentials and the database of the default DATABASE_URL. The integration tests use the same credentials.
RUN start-postgres \
    && su postgres -c "psql -c \"ALTER USER postgres PASSWORD 'postgres'\"" \
    && su postgres -c "createdb miniflux2" \
    && stop-postgres
ENV PGHOST=127.0.0.1 \
    PGUSER=postgres \
    PGPASSWORD=postgres

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Build the binary (/src/miniflux), then compile the packages and their tests with the race detector.
RUN go mod download \
    && make miniflux \
    && go test -race -run '^$' ./...

# Check that the image works, but do not let a failing test abort the build.
RUN make test || echo "WARNING: unit tests failed"
RUN start-postgres \
    && (make integration-test || echo "WARNING: integration tests failed") \
    && stop-postgres

# Everything is fetched. The scan runs offline.
ENV GOPROXY=off
