FROM rust:1.89-bookworm

ENV CARGO_TERM_COLOR=never
ENV RUSTFLAGS="-C debuginfo=2 -C force-frame-pointers=yes"

RUN rustup component add rustfmt clippy

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates pkg-config libssl-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN cargo fmt --all -- --check
RUN cargo clippy --workspace --all-targets --all-features -- -D warnings
RUN cargo test --workspace --all-features --locked
RUN cargo doc --workspace --no-deps
