# Scanner image for https://github.com/horizon-rust/horizon (main): the game client, its built-in server, the server
# tools and the crates that parse network packets, packs, mods and modpacks.
#
# The audit runs offline, so this build fetches every crate in both lockfiles (the workspace and launcher/), then builds
# the server programs and the test binaries of the crates that read untrusted input. threat_model.md, next to this file,
# says what to look at and how to run it. The image holds no Mojang files, so a world can't be started in it.

# Latest stable Rust, which is what the repository's CI uses.
FROM rust:1-trixie
ENV DEBIAN_FRONTEND=noninteractive
# The link headers CI installs (audio, controllers, keyboard, fonts), mold, and cmake for the bundled SDL.
RUN apt-get update && apt-get install -y --no-install-recommends \
      cmake mold pkg-config python3 \
      libasound2-dev libudev-dev libxkbcommon-x11-dev libfontconfig1-dev \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

ENV RUST_BACKTRACE=1 \
    CARGO_TERM_COLOR=never \
    CARGO_INCREMENTAL=0

# Every crate in both lockfiles, for every target and feature, so later builds stay offline.
RUN cargo fetch --locked \
    && cargo fetch --locked --manifest-path launcher/Cargo.toml

# The programs: the server and its tools, the friends relay, and the engine as the dedicated server ships it (no audio,
# no controllers). dev profile, so debug assertions and overflow checks are on.
RUN cargo build --locked -p horizon-server -p horizon-ctl -p horizon-prepare -p horizon-relay \
    && cargo build --locked -p horizon-game --no-default-features

# The test binaries of the crates that read untrusted input.
ENV HORIZON_SCAN_CRATES="-p horizon-protocol -p horizon-friends -p horizon-relay -p horizon-server -p horizon-assets -p horizon-pack-formats -p horizon-optifine -p horizon-shaders -p horizon-mod-package -p horizon-mod-wasm -p horizon-port-pack -p horizon-release-sign"
RUN cargo test --locked $HORIZON_SCAN_CRATES --lib --bins --tests --no-run

# Run the tests so the log shows the image works, without letting a failure abort the build.
RUN timeout 1200 cargo test --locked $HORIZON_SCAN_CRATES --lib --bins --tests --no-fail-fast \
    || echo "WARNING: cargo test reported failures"

# Everything is fetched. From here on cargo must not try to reach a registry.
ENV CARGO_NET_OFFLINE=true
