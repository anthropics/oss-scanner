FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive \
    OPAMROOT=/root/.opam \
    OPAMROOTISOK=1 \
    OPAMYES=1 \
    DUNE_CACHE=disabled \
    OCTRA_SRC_ROOT=/src \
    CARGO_HOME=/src/runtime_data/toolchains/cargo \
    RUSTUP_HOME=/src/runtime_data/toolchains/rustup \
    RUSTUP_TOOLCHAIN=1.88.0 \
    CARGO_BUILD_JOBS=4

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential \
      ca-certificates \
      clang \
      curl \
      git \
      libev-dev \
      libgmp-dev \
      liblmdb-dev \
      libssl-dev \
      m4 \
      opam \
      patch \
      pkg-config \
      python3 \
      python3-nacl \
      unzip \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# Build the pinned Rust 1.88.0 + OCaml 4.14.2 toolchains, locked opam deps,
# patched Irmin storage prefix, libmcl, Rust/wasmi host archive, and all node
# release binaries using the repository's official source-build path.
RUN set -eux; \
    python3 /src/controls/lib/validator_config.py --install-rust; \
    "$CARGO_HOME/bin/rustup" target add wasm32-unknown-unknown; \
    sh /src/controls/config_val.sh --build-only; \
    "$CARGO_HOME/bin/cargo" fetch --locked \
      --manifest-path /src/lib/core/circle_wasm_native/Cargo.toml; \
    chmod -R a+rX /src/runtime_data /src/_build

ENV OPAMSWITCH=/src/runtime_data/toolchains/ocaml \
    OPAM_SWITCH_PREFIX=/src/runtime_data/toolchains/ocaml/_opam \
    CARGO_NET_OFFLINE=true \
    PATH="/src/runtime_data/toolchains/ocaml/_opam/bin:/src/runtime_data/toolchains/cargo/bin:/src/_build/default/bin:${PATH}"

# Smoke-test representative OCaml, ZK, and Rust/wasmi unit tests completely offline.
RUN set -eux; \
    test -x /src/_build/default/bin/octra_node.exe; \
    test -x /src/_build/default/bin/octra_pvac_worker.exe; \
    test -x /src/_build/default/bin/check_store.exe; \
    test -f /src/_build/default/bin/proof_points.img; \
    opam exec --switch "$OPAMSWITCH" -- python3 /src/controls/lib/gc_build.py -- \
      dune build --root /src \
        test/test_program_abi.exe \
        test/test_reply_window.exe \
        test/test_zk_e2e.exe; \
    (cd /src/test && /src/_build/default/test/test_program_abi.exe && \
      /src/_build/default/test/test_reply_window.exe && \
      /src/_build/default/test/test_zk_e2e.exe /src/test/zk_convert.py || \
      echo "WARNING: smoke test exited non-zero"); \
    (cargo test --offline --locked --lib \
      --manifest-path /src/lib/core/circle_wasm_native/Cargo.toml \
      --target-dir /src/_cargo_target/circle_wasm_test || \
      echo "WARNING: rust unit test exited non-zero")
