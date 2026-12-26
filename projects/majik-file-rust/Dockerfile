FROM rust:1-bookworm

ENV CARGO_TERM_COLOR=never
ENV RUSTFLAGS="-C debuginfo=2 -C force-frame-pointers=yes"

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates curl file libssl-dev pkg-config \
      libwebkit2gtk-4.1-dev libxdo-dev librsvg2-dev wget patchelf \
    && rm -rf /var/lib/apt/lists/*

RUN rustup component add rustfmt clippy

COPY . /src
WORKDIR /src

RUN cargo fmt --all -- --check
RUN cargo clippy --workspace --all-targets --all-features -- -D warnings
RUN cargo test --workspace --all-features --locked
RUN cargo run --locked --features cli --bin mjkb -- --version
RUN cargo doc --workspace --no-deps
