FROM rust:1.95-trixie

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates clang cmake git libclang-dev lld nodejs pkg-config python3 libasound2-dev libdbus-1-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# GNU ld can take over 25 minutes to link the library tests on arm64, so use
# lld.
ENV CARGO_INCREMENTAL=0 \
    RUSTFLAGS="-C force-frame-pointers=yes -C link-arg=-fuse-ld=lld"

RUN cargo install --debug --locked cargo-nextest --root /usr/local

RUN cargo fetch --locked && cargo fetch --manifest-path fuzz/Cargo.toml

RUN cargo build --locked --profile ci-hosted --workspace --bins --jobs 4

# Tests are compiled here but not run: this step has network access, and some
# tests would join the live x0x network. Run them in the finished image, which
# has no network. Integration tests are left out because building all of them
# needs tens of GB; cargo can compile each one offline when it is needed.
# Compiling the library tests needs more than 16 GB of memory. The scanner's
# 64 GB build machine has enough; a small CI runner skips this step.
RUN gb=$(awk '/MemAvailable/ {print int($2 / 1048576)}' /proc/meminfo); \
    if [ "$gb" -ge 30 ]; then \
      cargo test --locked --profile ci-hosted --workspace --lib --no-run; \
    else \
      echo "WARNING: library tests not built: ${gb} GB of memory available, 30 GB needed"; \
    fi

ENV CARGO_NET_OFFLINE=true
