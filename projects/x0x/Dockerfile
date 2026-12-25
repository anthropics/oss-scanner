FROM rust:1.95-trixie

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates clang cmake git libclang-dev lld nodejs pkg-config python3 libasound2-dev libdbus-1-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# Line tables keep backtraces useful at a moderate image size. GNU ld can take
# over 25 minutes to link the library tests on arm64, so use lld.
ENV CARGO_INCREMENTAL=0 \
    CARGO_PROFILE_DEV_DEBUG=line-tables-only \
    CARGO_PROFILE_TEST_DEBUG=line-tables-only \
    RUSTFLAGS="-C force-frame-pointers=yes -C link-arg=-fuse-ld=lld"

RUN cargo install --locked cargo-nextest --root /usr/local

# Tests are compiled here but not run: this step has network access, and some
# tests would join the live x0x network. Run them in the finished image, which
# has no network. Integration tests are left out because building all of them
# needs tens of GB; cargo can compile each one offline when it is needed.
# The second build leaves x0xd and x0x with shipped features.
RUN cargo test --locked --workspace --lib --all-features --no-run \
    && cargo build --locked --workspace --bins \
    && cargo fetch --locked \
    && cargo fetch --manifest-path fuzz/Cargo.toml

ENV CARGO_NET_OFFLINE=true
