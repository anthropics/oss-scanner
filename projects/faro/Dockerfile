# Scanner image for https://github.com/felicabrera/faro.
#
# FARO is two things in one repository: the Go services (`faro-log`, `faro-verify`) and the
# Next.js audit explorer in web/. `make test` runs the Go tests over ./cmd/... and ./internal/...
# (the pattern ./... would also descend into web/node_modules, which is third-party). The explorer
# is built with `npm ci` from its lockfile. Everything is fetched here, while the network is up,
# so the offline audit can build and run the tests.

FROM golang:1.26.12-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    CGO_ENABLED=0 \
    GOTOOLCHAIN=local \
    NEXT_TELEMETRY_DISABLED=1

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git jq \
    && rm -rf /var/lib/apt/lists/*

# Node for the explorer (it needs >= 20.9), copied from the official image.
COPY --from=node:24-bookworm-slim /usr/local/bin/node /usr/local/bin/node
COPY --from=node:24-bookworm-slim /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Go: fetch every module the build and the tests need.
RUN go mod download && go mod verify

# Explorer: install from the lockfile; install scripts of dependencies stay blocked.
RUN cd web && npm config set loglevel error && npm ci --ignore-scripts

# Build with debug info and no inlining so stack traces and reproducers match the source, then
# compile every test binary without running it.
RUN go build -gcflags='all=-N -l' ./cmd/... ./internal/... \
    && go test -count=1 -run '^$' ./cmd/... ./internal/...

# Run the suites so the image is known to work, but do not let a failure abort the build. The
# tests do not use the network.
RUN (go test -count=1 -timeout 20m ./cmd/... ./internal/... || echo "WARNING: go test reported failures")
RUN cd web && (npm run lint && npm run typecheck || echo "WARNING: the explorer checks reported failures")

# The scan runs offline. Fail fast instead of waiting on the network if anything still tries to
# fetch a module.
ENV GOPROXY=off \
    GOSUMDB=off \
    GOFLAGS=-mod=mod

CMD ["bash"]
