FROM rust:1-trixie

ENV DEBIAN_FRONTEND=noninteractive \
    RUSTFLAGS="-C force-frame-pointers=yes" \
    RUST_BACKTRACE=short

# Install git and mercurial (used by Starship's VCS modules and CI tests),
# plus zsh and fish so the scanner can exercise shell init scripts offline.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git mercurial zsh fish \
    && rm -rf /var/lib/apt/lists/*

# Scanner contract: the checkout lives inside the image at /src.
COPY . /src
WORKDIR /src

# Fetch all crates while network access is available, then enforce offline mode.
RUN cargo fetch --locked
ENV CARGO_NET_OFFLINE=true

# Debug build with all workspace targets and features (battery, notify, config-schema).
RUN cargo build --locked --workspace --all-targets --all-features

# Run tests as a smoke check without letting container-specific failures abort the build.
RUN cargo test --locked --workspace --all-features || echo "WARNING: cargo test reported failures"
