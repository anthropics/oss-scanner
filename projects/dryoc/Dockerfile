# Scanner image for https://github.com/brndnmtthws/dryoc.
#
# The audit runs offline, so this build installs the toolchains, fetches every crate and Python package, and compiles
# the library, its tests, the fuzz targets and the Python bindings. threat_model.md, next to this file, says how to run
# each of them. Nothing here is specific to one CPU architecture.
FROM rust:1-trixie

ENV DEBIAN_FRONTEND=noninteractive \
    RUST_BACKTRACE=1 \
    UV_MANAGED_PYTHON=1 \
    UV_PYTHON=3.14

# libsodium, the oracle of the native compatibility tests, is compiled from source by a dev-dependency.
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates clang git pkg-config python3 \
    && rm -rf /var/lib/apt/lists/*

COPY --from=ghcr.io/astral-sh/uv:0.14.0 /uv /uvx /usr/local/bin/

# Stable builds and tests the crate. Nightly is for the portable SIMD backend, Miri, rustfmt and cargo-fuzz, and is not
# pinned because the project's CI does not pin it either.
RUN rustup component add clippy \
    && rustup target add wasm32-unknown-unknown \
    && rustup toolchain install nightly --profile minimal --allow-downgrade \
         --component clippy,llvm-tools,miri,rust-src,rustfmt \
    && cargo install --locked cargo-nextest \
    && cargo install --locked cargo-fuzz

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Only python/ commits a Cargo.lock. The other two are resolved once here and kept for the offline audit.
RUN cargo generate-lockfile \
    && cargo generate-lockfile --manifest-path fuzz/Cargo.toml \
    && cargo fetch --locked \
    && cargo fetch --locked --manifest-path fuzz/Cargo.toml \
    && cargo fetch --locked --manifest-path python/Cargo.toml

# The library and its tests, in the feature sets CI tests: the defaults plus wincode, `no_std` with and without
# `alloc`, and every feature on nightly. A step that fails fails the build, and primary_contact gets the log.
RUN cargo build --release --features wincode_0_6 \
    && cargo build --no-default-features \
    && cargo nextest run --no-run --cargo-profile ci --features wincode_0_6 \
    && cargo nextest run --no-run --cargo-profile ci --no-default-features --features alloc \
    && cargo +nightly nextest run --no-run --cargo-profile ci --all-features

# The fuzz targets, with AddressSanitizer, and the Miri sysroot.
RUN cargo +nightly fuzz build \
    && cargo +nightly miri setup

# The Python bindings, in python/.venv, with PyNaCl as the test-only libsodium oracle.
RUN uv python install "$UV_PYTHON" \
    && cd python && uv sync --locked

# Run the tests so the log shows that the image works, without letting a failing test abort the build.
RUN (timeout 900 cargo nextest run --cargo-profile ci --features wincode_0_6 \
      || echo "WARNING: the Rust tests reported failures") \
    && (cd python && timeout 600 uv run --locked pytest -q \
      || echo "WARNING: the Python tests reported failures")

# Everything is fetched. From here on cargo and uv must not wait for a registry that they cannot reach.
ENV CARGO_NET_OFFLINE=true \
    UV_OFFLINE=1
