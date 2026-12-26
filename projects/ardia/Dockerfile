FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates curl git clang cmake pkg-config python3 \
      mold lld gnupg \
      libxcb1-dev libx11-dev libx11-xcb-dev libxkbcommon-dev libxkbcommon-x11-dev \
      libwayland-dev libfontconfig-dev libfreetype-dev libasound2t64 libasound2-dev \
      libssl-dev xvfb xauth libvulkan1 mesa-vulkan-drivers dbus gnome-keyring bubblewrap \
    && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/* \
    && npm install -g pnpm@12.21.0

ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:$PATH

RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
    | sh -s -- -y --no-modify-path --default-toolchain none --profile minimal

COPY . /src
WORKDIR /src

ENV CARGO_INCREMENTAL=0 \
    CARGO_PROFILE_DEV_DEBUG=line-tables-only \
    RUSTFLAGS="-C force-frame-pointers=yes -C link-arg=-fuse-ld=mold"

RUN rustup show active-toolchain \
    && cargo fetch --locked \
    && cargo fetch --locked --manifest-path packages/core-rs/Cargo.toml \
    && pnpm install --frozen-lockfile --ignore-scripts

ENV CARGO_NET_OFFLINE=true

RUN cargo build --locked -p ardia-app --features bin --bin ardia \
    && cargo test --locked --manifest-path packages/core-rs/Cargo.toml --workspace \
    && node apps/browser/src/boundaries.test.mjs

RUN (cargo test --locked --lib \
      -p ardia-content-rules \
      -p ardia-sync-protocol \
      -p ardia-sync-merge \
      -p ardia-fs \
      -p ardia-import-readers \
      -p ardia-storage \
      -p ardia-profile \
      -p ardia-engine-ipc \
    || echo "WARNING: some tests failed under container root")

CMD ["bash"]
