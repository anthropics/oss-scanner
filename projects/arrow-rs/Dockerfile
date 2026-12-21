FROM rust:1

ENV DEBIAN_FRONTEND=noninteractive \
    RUSTFLAGS="-C force-frame-pointers=yes" \
    RUST_BACKTRACE=1 \
    CARGO_INCREMENTAL=0 \
    CARGO_PROFILE_DEV_DEBUG=0

RUN apt-get update && apt-get install -y --no-install-recommends \
      cmake protobuf-compiler python3-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN git submodule update --init --recursive \
    && rustup toolchain install \
    && cargo fetch

ENV CARGO_NET_OFFLINE=true

# Compile tests first so build failures abort the image; test failures below only warn.
RUN cargo test --workspace --all-features --lib --tests --no-run

RUN timeout 900 cargo test --workspace --all-features --lib --tests --no-fail-fast \
    || echo "WARNING: cargo test reported failures"
