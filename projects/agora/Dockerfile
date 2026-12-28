# Scanner image for https://github.com/felicabrera/agora.
#
# ÁGORA is a single Go module with no cgo and no non-Go build step (`make build` is
# `go build ./cmd/...`, `make test` is `go test ./...`). The module graph is fetched
# here, while the network is up, so the offline audit can build and run the tests. jq is
# only there so the tests of the release script run instead of being skipped.

FROM golang:1.26.12-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    CGO_ENABLED=0 \
    GOTOOLCHAIN=local

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git jq \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Fetch every module the build and the tests need while the network is still up.
RUN go mod download && go mod verify

# Build with debug info and no inlining so stack traces and reproducers match the
# source, then compile every test binary without running it.
RUN go build -gcflags='all=-N -l' ./... \
    && go test -count=1 -run '^$' ./...

# Run the suite so the image is known to work, but do not let a failing test abort
# the build. The tests do not use the network.
RUN (go test -count=1 -timeout 20m ./... || echo "WARNING: go test reported failures")

# The scan runs offline. Fail fast instead of waiting on the network if anything
# still tries to fetch a module.
ENV GOPROXY=off \
    GOSUMDB=off \
    GOFLAGS=-mod=mod

CMD ["bash"]
