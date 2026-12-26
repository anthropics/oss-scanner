FROM rust:1-bookworm

ENV CARGO_TERM_COLOR=never
ENV RUSTFLAGS="-C debuginfo=2 -C force-frame-pointers=yes"

RUN rustup component add rustfmt clippy

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates pkg-config libssl-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# This library intentionally does not track Cargo.lock. Resolve dependencies once
# during the network-enabled image build, then use that exact graph below.
RUN cargo generate-lockfile
RUN cargo fmt --all -- --check
RUN cargo clippy --locked --workspace --all-targets --all-features -- -D warnings
RUN cargo test --locked --workspace --all-features
RUN cargo doc --locked --workspace --no-deps
RUN cargo publish --dry-run --locked
