FROM debian:trixie

ENV DEBIAN_FRONTEND=noninteractive \
    CC=clang-19 \
    CXX=clang++-19
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git gdb make ninja-build clang-19 gcc g++ python3 python3-pip procps \
    && rm -rf /var/lib/apt/lists/*

# Rust toolchain, needed for Temporal support, which official releases ship with.
ENV RUSTUP_HOME=/opt/rustup \
    CARGO_HOME=/opt/cargo \
    PATH=/opt/cargo/bin:$PATH
RUN curl --proto '=https' --tlsv1.2 -fsSL https://sh.rustup.rs \
    | sh -s -- -y --profile minimal --default-toolchain stable

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Release build with the default configuration, using Clang as the official Linux binaries do, and Ninja
# to fit the scanner's build time limit. Produces /src/out/Release/node (also reachable as /src/node)
# and the cctest binary.
RUN ./configure --ninja && make -j"$(nproc)"

# Smoke test only; the full suite is run by the scanner as needed. Do not fail the build on test failures.
RUN ./node -p process.versions \
    && (python3 tools/test.py -j"$(nproc)" --mode=release \
          parallel/test-http-parser* parallel/test-tls-check-server-identity* parallel/test-permission-fs-read* \
        || echo "WARNING: smoke tests reported failures")
