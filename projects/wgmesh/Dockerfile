# Scanner image for https://github.com/atvirokodosprendimai/wgmesh.
#
# wgmesh is a Go WireGuard mesh builder: a decentralized mode (DHT discovery from a shared secret,
# peer exchange over UDP) and a centralized mode (SSH-driven config rollout from a state file).
# The repository's own Dockerfile is a slim runtime image; this one keeps the toolchain so the
# tests can run offline.

FROM golang:1.25-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    GOTOOLCHAIN=local

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git build-essential wireguard-tools iptables iproute2 \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

RUN go mod download && go mod verify

# Build with debug info and no inlining, then compile every test binary (with and without -race)
# without running it, so the caches are warm for the offline audit.
RUN go build -gcflags='all=-N -l' ./... \
    && go test -count=1 -run '^$' ./... \
    && go test -race -count=1 -run '^$' ./...

# Run the short suite so the image is known to work, but do not let a failing test abort the build.
# Tests that create WireGuard interfaces or touch iptables need privileges the container lacks.
RUN go test -short ./... || echo "WARNING: go test reported failures"
