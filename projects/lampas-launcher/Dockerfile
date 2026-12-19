FROM rust:1-trixie

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates clang cmake git pkg-config python3 \
      libfontconfig-dev libxcb1-dev libxkbcommon-dev libxkbcommon-x11-dev \
      libwayland-dev libvulkan-dev libvulkan1 libssl-dev libdbus-1-dev \
    && rm -rf /var/lib/apt/lists/*

RUN rustup component add rustfmt clippy

# Scanner contract: checkout lives at /src
COPY . /src
WORKDIR /src

ENV RUSTFLAGS="-C force-frame-pointers=yes"

RUN cargo fetch --locked

ENV CARGO_NET_OFFLINE=true

RUN cargo build --workspace --all-targets --locked

RUN cargo test --workspace --locked
