# Build the public Proa workspace using the toolchain pinned by rust-toolchain.toml.
FROM node:22-bookworm-slim AS node
FROM rust:1-bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential ca-certificates clang cmake git libssl-dev pkg-config python3 \
    && rm -rf /var/lib/apt/lists/*
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY . /src
WORKDIR /src
ARG CARGO_BUILD_JOBS=4
ENV CARGO_BUILD_JOBS=${CARGO_BUILD_JOBS} \
    CARGO_INCREMENTAL=0 \
    CARGO_PROFILE_DEV_DEBUG=1 \
    CARGO_PROFILE_TEST_DEBUG=1
RUN rustup show && cargo fetch --locked
# The CLI builds proa.config.rs with a separate lockfile embedded in the binary.
# Fetch its pinned crates too, as in scripts/run_proa_cli_acceptance.sh.
RUN mkdir -p /tmp/proa-config/src \
    && touch /tmp/proa-config/src/lib.rs \
    && cp proa_cli/src/config/runner/Cargo.toml.in /tmp/proa-config/Cargo.toml \
    && cp proa_cli/src/config/runner/Cargo.lock.in /tmp/proa-config/Cargo.lock \
    && cargo fetch --locked --manifest-path /tmp/proa-config/Cargo.toml \
    && rm -r /tmp/proa-config
ENV CARGO_NET_OFFLINE=true
# Default members are the framework, compiler, libraries and CLI, not linked demos.
RUN cargo build --locked
RUN cargo test --locked --lib
RUN cargo test --locked --tests \
    -p proa_core -p proa_dsl -p proa_macros -p proa_stream \
    -p proa_framework_core -p proa_framework_axum \
    -p rsjs -p rsjs_ir -p rsjs_macros \
    --features proa_core/html-to-markdown
