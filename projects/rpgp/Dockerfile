# The scanner supplies an rPGP checkout as the build context. All toolchains,
# crates and test data must be fetched here, before the scan loses network
# access.
FROM rust:1-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    RUSTFLAGS="-C force-frame-pointers=yes" \
    CARGO_PROFILE_RELEASE_DEBUG=2 \
    CARGO_PROFILE_RELEASE_STRIP=false

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates clang git pkg-config python3 \
    && rm -rf /var/lib/apt/lists/*

# The targets in fuzz/ are libFuzzer targets built with cargo-fuzz on nightly.
# CI runs the tests with cargo-nextest.
RUN rustup toolchain install nightly --profile minimal --component rust-src \
    && cargo install --locked cargo-fuzz cargo-nextest

COPY . /src
WORKDIR /src

# The ignored tests read SKS key dumps from the tests/tests submodule, which
# .gitmodules marks `update = none`.
RUN git submodule update --init --checkout --depth 1 tests/tests

# The library commits its Cargo.lock. The fuzz/ workspace does not, so resolve
# one here and keep it.
RUN cargo fetch --locked \
    && (cd fuzz && cargo generate-lockfile && cargo fetch --locked)

ENV CARGO_NET_OFFLINE=true

# Build with every feature, debug and release, plus the minimal configuration,
# and pre-compile the test binaries so they run offline.
RUN cargo build --locked --all-features \
    && cargo build --locked --release --all-features \
    && cargo nextest run --locked --all-features --no-run \
    && cargo nextest run --locked --release --features pqc --no-run \
    && cargo build --locked --no-default-features

# The fuzz profile enables overflow checks. Targets 18 and 19 need the
# forwarding feature. The binaries land in fuzz/target/<triple>/release/.
RUN cargo +nightly fuzz build -O --debug-assertions \
      --features draft-pqc,draft-wussler-openpgp-forwarding

# As in CI, the ignored tests run in release mode, where they are fast enough,
# and without `large-rsa`, which changes the key counts they expect.
# Keep the environment usable even if a test fails.
RUN cargo nextest run --locked --all-features --no-fail-fast \
    || echo "WARNING: rPGP tests reported failures"
RUN cargo nextest run --locked --release --features pqc --no-fail-fast \
      --run-ignored ignored-only \
    || echo "WARNING: rPGP ignored tests reported failures"
RUN cargo test --locked --all-features --doc \
    || echo "WARNING: rPGP doc tests reported failures"
