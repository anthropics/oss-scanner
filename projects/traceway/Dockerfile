# Traceway: Go backend (API + ingest), SvelteKit dashboard, Go CLI/MCP server.
# Builds every supported storage combination of the backend so the scanner can read and run all of them offline.
FROM debian:bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git build-essential xz-utils python3 \
    && rm -rf /var/lib/apt/lists/*

ARG GO_VERSION=1.27.5
RUN arch="$(dpkg --print-architecture)" \
    && curl -fsSL "https://go.dev/dl/go${GO_VERSION}.linux-${arch}.tar.gz" | tar -C /usr/local -xz
ENV PATH=/usr/local/go/bin:/root/go/bin:$PATH \
    GOTOOLCHAIN=local \
    GOFLAGS=-buildvcs=false

# Node major comes from the repository's .nvmrc (26).
ARG NODE_MAJOR=26
RUN arch="$(dpkg --print-architecture | sed 's/amd64/x64/')" \
    && file="$(curl -fsSL "https://nodejs.org/dist/latest-v${NODE_MAJOR}.x/SHASUMS256.txt" | grep -o "node-v[0-9.]*-linux-${arch}\.tar\.xz" | head -n1)" \
    && curl -fsSL "https://nodejs.org/dist/latest-v${NODE_MAJOR}.x/${file}" | tar -C /usr/local --strip-components=1 -xJ

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Dashboard (static SPA, embedded into the backend binary)
RUN cd frontend && npm ci && npm run build \
    && mkdir -p ../backend/static/frontend && cp -r build/. ../backend/static/frontend/

# Backend: the three supported build-tag combinations
#   (none)                          SQLite main DB + SQLite telemetry
#   telemetry_duckdb                SQLite main DB + DuckDB telemetry (cgo)
#   transactional_pg telemetry_ch   PostgreSQL + ClickHouse
RUN cd backend && go mod download \
    && CGO_ENABLED=0 go build -o /src/bin/traceway ./cmd/traceway \
    && CGO_ENABLED=1 go build -tags telemetry_duckdb -o /src/bin/traceway-duckdb ./cmd/traceway \
    && CGO_ENABLED=0 go build -tags "transactional_pg telemetry_ch" -o /src/bin/traceway-pgch ./cmd/traceway \
    && CGO_ENABLED=0 go build -o /src/bin/traceway-runner ./cmd/traceway-runner

# CLI and MCP server: read-only and write editions
RUN cd cli && go mod download \
    && go build -o /src/bin/traceway-cli ./cmd/traceway \
    && go build -tags write -o /src/bin/traceway-write ./cmd/traceway \
    && (cd test/evals && go mod download)

# Compile every test binary now so `go test` works without a network later.
RUN cd backend && go test -count=1 -run '^$' ./... >/dev/null \
    && CGO_ENABLED=1 go test -tags telemetry_duckdb -count=1 -run '^$' ./... >/dev/null \
    && go test -tags "transactional_pg telemetry_ch" -count=1 -run '^$' ./... >/dev/null \
    && cd ../cli && go test -count=1 -run '^$' ./... >/dev/null \
    && go test -tags write -count=1 -run '^$' ./... >/dev/null

# Cheap tests, so the image is known to work; a failure here does not fail the build.
# The PostgreSQL/ClickHouse tests need live databases and are not run.
RUN (cd backend && go test ./... > /tmp/backend-tests.log 2>&1 || echo "WARNING: backend tests reported failures"; tail -n 40 /tmp/backend-tests.log) \
    && (cd cli && go test ./... > /tmp/cli-tests.log 2>&1 || echo "WARNING: cli tests reported failures"; tail -n 40 /tmp/cli-tests.log) \
    && (cd frontend && npm test > /tmp/frontend-tests.log 2>&1 || echo "WARNING: frontend tests reported failures"; tail -n 40 /tmp/frontend-tests.log)
