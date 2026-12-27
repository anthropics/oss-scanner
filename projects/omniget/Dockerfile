FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates clang curl file git libclang-dev pkg-config python3 xz-utils \
      libwebkit2gtk-4.1-dev libayatana-appindicator3-dev librsvg2-dev libasound2-dev \
      libpipewire-0.3-dev libssl-dev ffmpeg \
    && rm -rf /var/lib/apt/lists/*

ARG NODE_VERSION=22.24.0
RUN case "$(dpkg --print-architecture)" in amd64) arch=x64 ;; arm64) arch=arm64 ;; *) exit 1 ;; esac \
    && cd /tmp \
    && curl -fsSLO "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-${arch}.tar.xz" \
    && curl -fsSL "https://nodejs.org/dist/v${NODE_VERSION}/SHASUMS256.txt" | grep " node-v${NODE_VERSION}-linux-${arch}.tar.xz$" | sha256sum -c - \
    && tar -xJf "node-v${NODE_VERSION}-linux-${arch}.tar.xz" -C /usr/local --strip-components=1 \
    && rm "node-v${NODE_VERSION}-linux-${arch}.tar.xz" \
    && corepack enable

ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:$PATH \
    COREPACK_ENABLE_DOWNLOAD_PROMPT=0
RUN curl -fsSL https://sh.rustup.rs | sh -s -- -y --profile minimal --default-toolchain none

COPY . /src
WORKDIR /src

# Installs the version pinned in rust-toolchain.toml.
RUN rustup toolchain install

RUN pnpm install --frozen-lockfile && pnpm build

# Line tables keep backtraces useful without a very large target directory.
ENV CARGO_PROFILE_DEV_DEBUG=line-tables-only \
    CARGO_PROFILE_TEST_DEBUG=line-tables-only \
    CARGO_INCREMENTAL=0
# Fetches every dependency, so any crate in the workspace can be compiled offline.
RUN cd src-tauri && cargo fetch --locked

# Builds the crates that handle untrusted input: extractors and downloads, the connection between
# two computers, file conversion, developer tools and the relay server.
# To build the desktop app and its MCP server: cd /src/src-tauri && cargo build --offline -p omniget
RUN cd src-tauri && cargo build --locked --jobs 4 \
      -p omniget-core -p omniget-link -p omniget-convert -p omniget-devtools \
      -p omniget-fullcontrol -p omniworld-server
RUN cd src-tauri && cargo test --locked --no-run --jobs 2 \
      -p omniget-link -p omniget-convert -p omniget-devtools -p omniworld-server
