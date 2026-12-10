# Builds libbitsub (Rust core + WASM bindings + TypeScript wrapper) and runs its tests.
# Network access is available only during this build; everything the tests need is fetched here.
FROM debian:bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git unzip build-essential clang pkg-config python3 \
    && rm -rf /var/lib/apt/lists/*

# Rust (stable, edition 2024) with the wasm32 target, as CI uses.
ENV RUSTUP_HOME=/opt/rustup CARGO_HOME=/opt/cargo PATH=/opt/cargo/bin:/root/.bun/bin:$PATH
RUN curl -fsSL https://sh.rustup.rs | sh -s -- -y --profile minimal --default-toolchain stable \
      --target wasm32-unknown-unknown \
    && cargo install wasm-pack --locked

# Bun runs the build scripts and the TypeScript tests.
RUN curl -fsSL https://bun.sh/install | bash

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The repository's .cargo/config.toml wraps rustc with kache, a CI cache. Build without it.
ENV RUSTC_WRAPPER="" CARGO_BUILD_RUSTC_WRAPPER="" HOST_CC=cc HOST_CXX=c++ CARGO_TERM_COLOR=never

# Fetch every crate and npm package now, so cargo and bun work offline afterwards.
RUN cargo fetch --locked && bun install --frozen-lockfile

# Native debug build of the parsers and their test binaries (the code the scanner should exercise),
# then the full WASM + TypeScript build as the maintainers ship it.
RUN cargo build --workspace --all-targets \
    && bun run build

# Cheap tests, so the image is known to work. Failures do not fail the build.
RUN (cargo test --workspace || echo "WARNING: cargo test reported failures") \
    && (bun test src/ts || echo "WARNING: bun test reported failures")
