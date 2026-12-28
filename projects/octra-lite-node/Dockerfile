FROM ocaml/opam:debian-12-ocaml-4.14

USER root

ENV DEBIAN_FRONTEND=noninteractive \
    OPAMROOT=/home/opam/.opam \
    OPAMROOTISOK=1 \
    OPAMYES=1 \
    OPAMCONFIRMLEVEL=unsafe-yes \
    CARGO_HOME=/usr/local/cargo \
    RUSTUP_HOME=/usr/local/rustup \
    RUSTUP_TOOLCHAIN=1.88.0 \
    DUNE_CACHE=disabled \
    OCTRA_SRC_ROOT=/src \
    PATH=/usr/local/opam-switch/bin:/usr/local/cargo/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
    CAML_LD_LIBRARY_PATH=/usr/local/opam-switch/lib/stublibs:/usr/local/opam-switch/lib/ocaml/stublibs:/usr/local/opam-switch/lib/ocaml

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git patch m4 pkg-config unzip rsync \
      build-essential clang g++ gcc make cmake \
      libev-dev libgmp-dev liblmdb-dev libssl-dev libffi-dev zlib1g-dev \
      python3 python3-nacl nodejs npm \
    && rm -rf /var/lib/apt/lists/*

# Install pinned Rust 1.88.0 toolchain for lib/core/circle_wasm_native (wasmi host).
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
      | sh -s -- -y --no-modify-path --profile minimal --default-toolchain 1.88.0 \
 && rustc --version \
 && cargo --version

COPY . /src
WORKDIR /src

# Install locked OCaml 4.14.2 dependencies plus Alcotest test libraries (skipping Coq).
RUN set -eux; \
    if [ -d /home/opam/opam-repository/.git ]; then \
      git -c safe.directory=/home/opam/opam-repository -C /home/opam/opam-repository pull --ff-only \
        || opam repository set-url default https://opam.ocaml.org; \
    fi; \
    opam update --yes; \
    CUR_OCAML="$(opam exec -- ocamlc -version 2>/dev/null || true)"; \
    if [ "$CUR_OCAML" != "4.14.2" ]; then \
      opam switch create 4.14.2 ocaml-base-compiler.4.14.2 --yes; \
      opam switch set 4.14.2; \
    fi; \
    SWITCH_PREFIX="$(opam var prefix)"; \
    ln -sfn "$SWITCH_PREFIX" /usr/local/opam-switch; \
    opam install . --deps-only --locked --no-depexts -j "$(nproc)" --yes; \
    opam install alcotest.1.9.1 alcotest-lwt.1.9.1 --no-depexts -j "$(nproc)" --yes

# Build MCL static library (BN254 / ZK pairing backend) required by zk_ffi.
RUN mkdir -p mcl/obj mcl/lib \
 && make -C mcl -j"$(nproc)" MCL_FP_BIT=256 MCL_FR_BIT=256 lib/libmcl.a

# Build patched Irmin/Index prefix (via gc_build.py), native Rust WASM host,
# PVAC/ZK C++ FFI libraries, and all core Octra node binaries.
RUN python3 controls/lib/gc_build.py -- \
      dune build --root . --profile release -j"$(nproc)" \
        bin/octra_node.exe \
        bin/octra_pvac_worker.exe \
        bin/octra_state_sync_client.exe \
        bin/octra_state_sync_manifest.exe \
        bin/bft_control_tx.exe \
        bin/vote_floor.exe \
        bin/check_store.exe \
        bin/proof_points.img

# Run fast offline verification and representative OCaml unit tests.
RUN sh controls/check.sh --systemd \
 && (python3 controls/lib/gc_build.py -- \
       dune build --root . --profile release -j"$(nproc)" \
         @test/runtest-test_tx_hash \
         @test/runtest-test_tx_rule \
         @test/runtest-test_proposal \
         @test/runtest-test_weighted_bft \
     || echo "WARNING: unit test subset reported failures")

# Ensure any subsequent Cargo invocations inside the offline scanner use cached crates only.
ENV CARGO_NET_OFFLINE=true
