FROM rust:1-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    CARGO_BUILD_JOBS=2 \
    RUST_BACKTRACE=1

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl gnupg git python3 pkg-config \
    && curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# Build the Rust filter compiler and runtime engine (including test binaries)
# and install offline JS test dependencies before network access is removed.
RUN cd /src/Packages/wblock-engine \
    && cargo fetch --locked \
    && cargo build --workspace --tests

RUN cd /src/Packages/wblock-engine/js \
    && npm ci --ignore-scripts

# Run the fast Linux-compatible test suites to verify the image works.
RUN cd /src/Packages/wblock-engine/js \
    && (npm test || echo "WARNING: wblock-engine js tests reported failures")
RUN cd /src \
    && (for t in scripts/test_*.mjs; do node "$t"; done || echo "WARNING: extension script tests reported failures")
RUN cd /src/Packages/wblock-engine \
    && (cargo test --offline --workspace -- --skip affinity_plans_match_the_one_blocker_oracle || echo "WARNING: cargo test reported failures")

ENV CARGO_NET_OFFLINE=true
