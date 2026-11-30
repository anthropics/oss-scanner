# Tapyrus Core, built against its own depends tree (boost, libevent, zeromq and Berkeley DB compiled from source),
# without the GUI, USDT tracing, the fuzz targets, the benchmarks or the utilities (tapyrus-tx, tapyrus-genesis,
# tapyrus-verify):
#   /src/build       like a release: RelWithDebInfo (-O2 -g) with frame pointers; tapyrusd, tapyrus-cli, test_tapyrus
# ccache keeps the objects, so returning to the scanned revision after a checkout or patch is quick.
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUTF8=1 \
    CCACHE_DIR=/ccache \
    CCACHE_MAXSIZE=10G

RUN apt-get update && apt-get install -y --no-install-recommends \
      automake build-essential ca-certificates ccache cmake curl git libtool make patch pkg-config xz-utils \
      python3 python3-zmq \
    && rm -rf /var/lib/apt/lists/*

# Build the depends tree before copying the rest of the checkout, so that a change outside depends/ does not
# rebuild it. NO_QT, NO_USDT and NO_UPNP leave out the GUI, tracing and UPnP packages; the wallet (BDB) stays,
# since the federation management functional test uses wallet RPCs.
COPY depends /src/depends
RUN make -C /src/depends -j"$(nproc)" NO_QT=1 NO_USDT=1 NO_UPNP=1 \
    && rm -rf /src/depends/sources /src/depends/work

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The scanner's clone is not recursive; libsecp256k1 is a submodule.
RUN git -c credential.helper= submodule update --init --recursive --depth=1

# The depends toolchain sets the RelWithDebInfo flags to its release flags (-O2), without -g; add it back here.
# BUILD_GIT_TAG labels this build apart from CI and local ones: -version and debug.log read
# v<CLIENT_VERSION_STRING>-oss-scanner-build.
RUN cmake -S /src -B /src/build \
      --toolchain "/src/depends/$(/src/depends/config.guess)/toolchain.cmake" \
      -DCMAKE_BUILD_TYPE=RelWithDebInfo \
      -DCMAKE_C_FLAGS="-g -fno-omit-frame-pointer" \
      -DCMAKE_CXX_FLAGS="-g -fno-omit-frame-pointer -DBUILD_GIT_TAG='\"v\" CLIENT_VERSION_STRING \"-oss-scanner-build\"'" \
      -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
      -DBUILD_GUI=OFF -DENABLE_TRACING=OFF -DBUILD_FUZZ_TEST=OFF -DENABLE_BENCH=OFF \
      -DBUILD_UTILS=OFF -DBUILD_GENESIS=OFF -DBUILD_SCRIPT_VERIFY=OFF \
      -DENABLE_WALLET=ON -DWITH_BDB=ON -DENABLE_ZMQ=ON -DENABLE_TESTS=ON \
    && cmake --build /src/build -j"$(nproc)" \
    && ccache --show-stats

# Fail the build only on what cannot flake: binaries that start, and carry the build label.
RUN /src/build/bin/tapyrusd -version | grep -q -- '-oss-scanner-build$' \
    && /src/build/bin/tapyrus-cli -version > /dev/null \
    && /src/build/bin/test_tapyrus --list_content > /dev/null 2>&1

# Show in the build log that the tests run offline, without failing the build on a broken or flaky test.
# test_runner.py runs nothing when BUILD_UTILS is off, so the functional tests are started directly. Both set
# setup_clean_chain, so they need no chain cache from create_cache.py.
RUN (timeout --kill-after=5 600 ctest --test-dir /src/build --output-on-failure --timeout 300 \
      -R '^(checkdatasig_tests|script_tests|transaction_tests|xfieldhistory_tests)$' \
      || echo "WARNING: ctest reported failures") \
    && mkdir -p /tmp/functional-logs \
    && (cd /src/test/functional && printf '%s\n' \
          feature_federation_management.py \
          p2p_federation_block.py \
        | timeout --kill-after=5 1200 xargs -P"$(nproc)" -I{} sh -c \
          'if python3 {} > /tmp/functional-logs/{}.log 2>&1; then echo "PASS {}"; \
           else echo "FAIL {}"; tail -n 40 /tmp/functional-logs/{}.log; fi' \
      || echo "WARNING: functional tests reported failures")
