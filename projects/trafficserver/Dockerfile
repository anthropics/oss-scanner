# Apache Traffic Server (https://github.com/apache/trafficserver): AddressSanitizer build of master for the OSS scanner.
# Starts from the project's own CI image (github.com/apache/trafficserver-ci, docker/fedora45), which carries every
# library CI builds against. Builds the dev-asan preset with clang, the experimental plugins (in scope), the libFuzzer
# harnesses in tests/fuzzing and the Uranium test plugins, installs under /opt/ats, fetches what the tests would
# otherwise download (proxy-verifier, the Python packages) so they run offline, and runs ctest.
FROM ghcr.io/apache/trafficserver-ci/fedora:45

# The image ships clang's ASAN and libFuzzer runtimes (compiler-rt) but not gcc's libasan, so build with clang.
# The fuzz targets link with lld, and llvm brings llvm-symbolizer so sanitizer reports name functions and lines.
# The ESI unit tests' DbgCtl stub (plugins/esi/test/print_funcs.cc) leaks its tag names at startup; LeakSanitizer
# then fails Catch2's test listing, which aborts the whole ctest run, so that one test-only file is suppressed.
RUN dnf -y install lld llvm && dnf clean all \
    && echo "leak:plugins/esi/test/print_funcs.cc" > /etc/lsan.supp
ENV CC=clang \
    CXX=clang++ \
    LIB_FUZZING_ENGINE=-fsanitize=fuzzer \
    LSAN_OPTIONS=suppressions=/etc/lsan.supp

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# dev-asan is a Debug build with ASAN in /src/build-dev-asan. Warnings stay warnings, so a newer compiler cannot
# fail the image. The library roots and the OpenTelemetry, WASM and cripts plugins follow the ci-fedora preset.
# fuzzer-no-link adds the coverage hooks libFuzzer steers by; programs that do not link libFuzzer run as usual.
# ENABLE_URTEST builds the Uranium test plugins and downloads proxy-verifier while configuring.
# Started as root, traffic_server switches to nobody, so nobody owns the install's var directory. The fuzzers look for
# their shared libraries in tests/fuzzing/lib, which the build only partly fills, so the installed ones are copied in.
# HTTP/3 needs nothing extra: the system OpenSSL has native QUIC, which also covers fuzz_http3frame.
# An ASAN Debug compile or link can take up to 3 GB, so the build and ctest run one job per 3 GB of available memory,
# at most one per CPU. A job per CPU ran a 32-CPU, 32 GB build host out of memory.
RUN J=$(awk -v n="$(nproc)" '/MemAvailable/ {j = int($2 / 3145728); if (j > n) j = n; if (j < 1) j = 1; print j}' /proc/meminfo) \
    && cmake --preset dev-asan \
      -DCMAKE_COMPILE_WARNING_AS_ERROR=OFF \
      -DCMAKE_INSTALL_PREFIX=/opt/ats \
      "-DCMAKE_C_FLAGS=-fsanitize=address -fsanitize=fuzzer-no-link" \
      "-DCMAKE_CXX_FLAGS=-fsanitize=address -fsanitize=fuzzer-no-link" \
      -DBUILD_EXPERIMENTAL_PLUGINS=ON -DENABLE_EXAMPLE=ON \
      -DOPENSSL_ROOT_DIR=/usr -DCURL_ROOT=/usr -Dopentelemetry_ROOT=/opt -Dwamr_ROOT=/opt \
      -DENABLE_OTEL_TRACER=ON -DENABLE_WASM_WAMR=ON -DENABLE_CRIPTS=ON \
      -DENABLE_FUZZING=ON -DENABLE_URTEST=ON \
    && cmake --build build-dev-asan -j"$J" \
    && cmake --install build-dev-asan \
    && chown -R nobody: /opt/ats/var \
    && cp -an /opt/ats/lib/*.so* build-dev-asan/tests/fuzzing/lib/

# Uranium's Python packages, pinned by tests/uv.lock, into the venv its runner uses (build-dev-asan/tests/.venv).
# The runner adds the fast-diff extra on this OS.
RUN uv --project build-dev-asan/tests sync --locked --extra fast-diff

# Unit tests, with the same job limit. A failing test does not abort the build; the summary stays in build-dev-asan/ctest.log.
RUN J=$(awk -v n="$(nproc)" '/MemAvailable/ {j = int($2 / 3145728); if (j > n) j = n; if (j < 1) j = 1; print j}' /proc/meminfo) \
    && cd build-dev-asan \
    && { ctest -j"$J" --output-on-failure --timeout 300 > ctest.log 2>&1 \
         || echo "WARNING: ctest reported failures, see /src/build-dev-asan/ctest.log"; } \
    && { grep -E "tests passed|tests failed" ctest.log || tail -n 20 ctest.log; }

# Everything is fetched by now; keep uv from reaching for the network when the tests run.
ENV UV_OFFLINE=1

# Run the end-to-end suite with:  build-dev-asan/tests/urtest.sh -n 2 [-k <expression>]
# Run a fuzzer with:             build-dev-asan/tests/fuzzing/fuzz_http -max_total_time=60
