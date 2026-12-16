# Dockerfile for https://github.com/anthropics/oss-scanner.
#
# It builds youki with debug info and compiles the workspace tests. The scan
# runs without network access, so all crates are fetched here. The youki
# binary is target/debug/youki, and tests/contest/contest/bundle.tar.gz has a
# rootfs for running containers. See THREAT_MODEL.md for what youki treats as
# a vulnerability.
#
# On cgroup v2, youki cannot start a container inside this image until all
# processes leave the root cgroup. Run these commands as root first:
#
#   mkdir /sys/fs/cgroup/init
#   for p in $(cat /sys/fs/cgroup/cgroup.procs); do echo $p > /sys/fs/cgroup/init/cgroup.procs 2>/dev/null || true; done
#   sed 's/\b\w/+&/g' /sys/fs/cgroup/cgroup.controllers > /sys/fs/cgroup/cgroup.subtree_control

FROM rust:1-trixie

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        libelf-dev \
        libseccomp-dev \
        pkg-config \
        zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# Install the toolchain that rust-toolchain.toml pins, and fetch all crates.
RUN rustup toolchain install \
    && cargo fetch --locked

# Build from the workspace root like scripts/build.sh, so youki gets the same
# features as a release build.
RUN cargo build --locked --bin youki \
    && cargo test --locked --workspace --no-run

ENV CARGO_NET_OFFLINE=true
