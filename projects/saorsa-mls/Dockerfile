FROM rust:1.95-trixie

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates clang cmake git libclang-dev pkg-config python3 \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# Line tables keep backtraces useful without very large test binaries.
ENV CARGO_PROFILE_DEV_DEBUG=line-tables-only \
    CARGO_PROFILE_TEST_DEBUG=line-tables-only \
    RUSTFLAGS="-C force-frame-pointers=yes"

# This library does not commit Cargo.lock; the build resolves one and keeps it.
RUN cargo build --all-targets --all-features

ENV CARGO_NET_OFFLINE=true

RUN cargo test --lib --all-features || echo "WARNING: cargo test reported failures"
