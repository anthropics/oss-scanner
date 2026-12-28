# Scanner image for https://github.com/highflame-ai/zeroid (main).
#
# Builds the server, compiles the Go tests, and installs a local Postgres so the server can run offline:
#
#   zeroid-dev    starts Postgres (127.0.0.1:5432), then ZeroID on :8899 with /src/zeroid.yaml

# Same Go version as go.mod's toolchain line. A newer toolchain line is downloaded during this build.
FROM golang:1.27.5-trixie

RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      ca-certificates curl git jq make openssl postgresql \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

RUN go mod download
RUN go build -o /usr/local/bin/zeroid ./cmd/zeroid && go build ./... && make setup-keys

# Compile and link the tests of every module, with the flags CI uses, without running them (-exec /bin/true):
# the TestMain of tests/integration starts a container.
RUN go test -race -exec /bin/true ./... ./pkg/authjwt/... ./pkg/dpop/... ./pkg/jwks/...

# The user, password and database that zeroid.yaml expects.
RUN service postgresql start \
    && su postgres -c "psql -c \"CREATE USER zeroid WITH PASSWORD 'zeroid'\"" \
    && su postgres -c "createdb -O zeroid zeroid" \
    && service postgresql stop

RUN printf '%s\n' \
      '#!/bin/sh' \
      'set -e' \
      'service postgresql start' \
      'until pg_isready -q -h 127.0.0.1; do sleep 1; done' \
      'cd /src && exec zeroid -config zeroid.yaml' \
      > /usr/local/bin/zeroid-dev \
    && chmod +x /usr/local/bin/zeroid-dev
