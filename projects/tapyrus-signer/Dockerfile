# syntax=docker/dockerfile:1
# Tapyrus Signer, built as tapyrus-integration-tests builds it (cargo build --release with Rust 1.82), with debug info
# and frame pointers kept, and the test binaries pre-built for offline use.
#   /src/target/release/tapyrus-signerd   the signer daemon
#   /src/target/release/tapyrus-setup     the key generation / federation setup tool
# The "dump" feature (debug dumps of signing state) is left out, as in release images.
# One Tapyrus Core v0.7.2 node (the latest release) is included to test the signer's RPC client against real responses:
#   /opt/tapyrusd   dev-mode datadir; RPC on 127.0.0.1:12381 as user/pass, which the #[ignore]d tests in rpc.rs expect
FROM tapyrus/tapyrusd:v0.7.2@sha256:3ef027bb32855d771b632d65a004b5b6a55a06da1f37d39cad181c3329fb9d82 AS tapyrus-node

# The release binaries need glibc 2.38, so this image is Ubuntu 24.04 like theirs, not Debian bookworm.
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive \
    RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:$PATH \
    RUSTFLAGS="-C force-frame-pointers=yes" \
    CFLAGS="-g -fno-omit-frame-pointer" \
    CARGO_PROFILE_RELEASE_DEBUG=2 \
    CARGO_PROFILE_RELEASE_STRIP=false

# m4 is needed to build the GMP that gmp-mpfr-sys bundles. redis-server is installed because the signers exchange every
# protocol message through Redis; tapyrus-signerd and the #[ignore]d tests in net.rs need one running.
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates curl git m4 redis-server \
    && rm -rf /var/lib/apt/lists/*

RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
      | sh -s -- -y --no-modify-path --profile minimal --default-toolchain 1.82.0 \
    && rustc --version

COPY --from=tapyrus-node /usr/local/bin/tapyrusd /usr/local/bin/tapyrus-cli /usr/local/bin/tapyrus-genesis \
     /usr/local/bin/

# A dev-mode node whose genesis is signed with a throwaway key, kept in /opt/tapyrusd/signblock.key so that blocks can
# be signed with `generatetoaddress <n> <address> <key>`. maxtipage keeps the node out of initial block download,
# where it refuses getnewblock. Start it with: tapyrusd -datadir=/opt/tapyrusd -daemon
RUN <<'EOF'
set -eu
D=/opt/tapyrusd
mkdir -p "$D"
KEYS=$(tapyrus-genesis -dev -generatekey)
echo "$KEYS" | sed -n 's/^private key: //p' > "$D/signblock.key"
PUB=$(echo "$KEYS" | sed -n 's/^public key: //p')
tapyrus-genesis -dev -signblockpubkey="$PUB" -signblockprivatekey="$(cat "$D/signblock.key")" -time=1735689600 \
  > "$D/genesis.dat"
cat > "$D/tapyrus.conf" <<CONF
dev=1
server=1
maxtipage=4294967295
[dev]
rpcport=12381
rpcbind=127.0.0.1
rpcallowip=127.0.0.1
rpcuser=user
rpcpassword=pass
listen=0
fallbackfee=0.0002
CONF
EOF

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Cargo.lock is committed; fetch every crate (and the curv git dependency) while the network is available.
RUN cargo fetch --locked

ENV CARGO_NET_OFFLINE=true

# Label this build apart from CI and local ones: --version reads <version>+oss-scanner-build. The two clap .version()
# calls are edited in /src and left that way, so every later build in this image carries the label; the build stops
# here if upstream has changed them.
RUN sed -i 's/\.version(env!("CARGO_PKG_VERSION"))/.version(concat!(env!("CARGO_PKG_VERSION"), "+oss-scanner-build"))/' \
      src/command_args.rs src/bin/tapyrus-setup.rs \
    && test "$(grep -l '"+oss-scanner-build"' src/command_args.rs src/bin/tapyrus-setup.rs | wc -l)" -eq 2

RUN cargo build --locked --release \
    && cargo test --locked --release --no-run

# Fail the build only on what cannot flake: binaries that start, and carry the build label.
RUN /src/target/release/tapyrus-signerd --version | grep -q -- '+oss-scanner-build$' \
    && /src/target/release/tapyrus-setup --version | grep -q -- '+oss-scanner-build$' \
    && tapyrusd -version > /dev/null \
    && redis-server --version > /dev/null

# Show in the build log that the tests run offline, without failing the build on a broken or flaky test. The two RPC
# tests run against the node, which is then stopped and its chain removed, so it starts again from the genesis block.
RUN (timeout --kill-after=5 900 cargo test --locked --release --lib --test tapyrus-signer \
      || echo "WARNING: cargo test reported failures") \
    && (timeout --kill-after=5 300 cargo test --locked --release --doc \
      || echo "WARNING: doc tests reported failures") \
    && tapyrusd -datadir=/opt/tapyrusd -daemon > /dev/null \
    && (i=0; until tapyrus-cli -datadir=/opt/tapyrusd getblockcount > /dev/null 2>&1 || [ "$i" -ge 60 ]; do \
          i=$((i + 1)); sleep 1; done) \
    && (timeout --kill-after=5 300 cargo test --locked --release --lib rpc::tests -- --ignored \
      || echo "WARNING: RPC tests against tapyrusd reported failures") \
    && tapyrus-cli -datadir=/opt/tapyrusd stop > /dev/null \
    && while pgrep -x tapyrusd > /dev/null; do sleep 1; done \
    && rm -rf /opt/tapyrusd/dev-*
