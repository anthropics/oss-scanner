# Sillar has no third-party crates and no build-time system libraries: a C linker and stable Rust are enough.
FROM debian:bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    RUSTUP_HOME=/opt/rustup \
    CARGO_HOME=/opt/cargo \
    PATH=/opt/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
    CARGO_INCREMENTAL=0
# Fonts are only needed to paint text; the browser finds them at run time.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl build-essential git python3 fonts-liberation2 fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/*
RUN curl -sSf https://sh.rustup.rs | sh -s -- -y --profile minimal --default-toolchain stable -c clippy -c rustfmt \
    && rustup component add rust-src

# Sillar refuses to run as root, because its sandbox cannot work that way. Run the browser as this user.
RUN useradd --create-home --shell /bin/bash browser

COPY . /src
WORKDIR /src

# The browser itself, with line tables: /src/target/debug/sillar
RUN cargo build --locked -p sillar

# Test binaries of the crates that read untrusted input, so the audit starts with them built.
RUN cargo test --locked --no-run \
      -p sillar-js -p sillar-js-compiler -p sillar-js-mem -p sillar-wasm -p sillar-html -p sillar-dom -p sillar-css \
      -p sillar-url -p sillar-net -p sillar-tls -p sillar-crypto -p sillar-codec -p sillar-image -p sillar-text \
      -p sillar-media -p sillar-codecs -p sillar-av1 -p sillar-vp8 -p sillar-opus -p sillar-pdf -p sillar-svg \
      -p sillar-protocol -p sillar-arch -p sillar-sys-jail

# Cheap tests, to know the image works. A failure here does not stop the build.
RUN cargo test --locked -p sillar-js-mem -p sillar-codec -p sillar-html -p sillar-url -p sillar-protocol \
    || echo "WARNING: some tests failed"
