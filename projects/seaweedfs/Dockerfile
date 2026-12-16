# Builds SeaweedFS from the checkout at /src: the Go `weed` binary (master, volume, filer, S3, IAM, admin, mount,
# WebDAV, SFTP) and the Rust volume server in seaweed-volume/. Everything needed to rebuild and test offline stays in
# the image: the Go module and build caches, and the cargo registry and target directory.
FROM docker.io/library/rust:1-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    PATH=/usr/local/go/bin:/root/go/bin:$PATH \
    CGO_ENABLED=0

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git make jq procps fuse3 python3 \
    && rm -rf /var/lib/apt/lists/*

# Go from the official image, at least the version go.mod asks for. GOTOOLCHAIN=local at the end keeps it from
# trying to download another toolchain offline.
COPY --from=docker.io/library/golang:1.27-bookworm /usr/local/go /usr/local/go

COPY . /src
WORKDIR /src

RUN go mod download && go version

# One multi-call binary; `weed master`, `weed volume`, `weed filer`, `weed s3`, `weed server -s3` and so on.
RUN go build -o /usr/local/bin/weed ./weed && weed version

# Compile every package and its tests once, so reproducers, patches and tests build fast and offline.
RUN go build ./weed/... && go test -count=1 -run '^$' ./weed/... > /dev/null

# Baseline tests for the security-sensitive areas: S3 auth and policy, IAM, JWT/security, and the filer and volume
# HTTP handlers. A failing test must not abort the build.
RUN go test -short -p 4 -timeout 20m \
      ./weed/s3api/... ./weed/iam/... ./weed/iamapi/... ./weed/security/... ./weed/server/... \
    || echo 'WARNING: baseline Go tests reported failures'

# Rust volume server (drop-in for `weed volume`), with the default 5-byte offsets as in production builds.
# build.rs uses the protoc from protoc-bin-vendored, so no system protobuf is needed.
RUN cd seaweed-volume && cargo fetch --locked && cargo build --release --locked \
    && cargo test --locked --no-run \
    && install -m 0755 target/release/weed-volume /usr/local/bin/weed-volume

# Reproducers and patches must build with the network disabled.
ENV GOPROXY=off \
    GOSUMDB=off \
    GOTOOLCHAIN=local \
    CARGO_NET_OFFLINE=true

CMD ["bash"]
