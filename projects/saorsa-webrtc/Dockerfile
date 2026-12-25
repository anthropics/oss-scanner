FROM rust:1.95-bookworm

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates clang cmake git libclang-dev pkg-config python3 libasound2-dev libdbus-1-dev libglib2.0-dev libgtk-3-dev libsoup2.4-dev libwebkit2gtk-4.0-dev libjavascriptcoregtk-4.0-dev librsvg2-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# Line tables keep backtraces useful without very large test binaries.
ENV CARGO_PROFILE_DEV_DEBUG=line-tables-only \
    CARGO_PROFILE_TEST_DEBUG=line-tables-only \
    RUSTFLAGS="-C force-frame-pointers=yes"

# This workspace does not commit Cargo.lock; the build resolves one and keeps it.
# Tests are compiled here but not run: this step has network access and some
# tests open sockets. Run them in the finished image, which has no network.
RUN cargo build --workspace --all-targets --all-features

ENV CARGO_NET_OFFLINE=true
