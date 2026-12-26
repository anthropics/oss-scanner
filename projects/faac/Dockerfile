# OSS Scanner build for FAAC (https://github.com/FreewareAdvancedAudio/faac).
#
# FAAC is a dependency-free C AAC encoder/decoder suite (libfaac, libfaad,
# libfaar, libfaam) with the faac/faad/faar/faam CLI tools. Two builds:
#
#   /src/build       gcc, debugoptimized, debug info + frame pointers, the full
#                    upstream `meson test` suite.
#   /src/build-asan  clang, ASan + UBSan over the same code, so a finding — or an
#                    OSS-Fuzz crash report — can be reproduced and validated
#                    without a rebuild. There is no coverage-guided fuzzing in
#                    this image: OSS-Fuzz already fuzzes these same harnesses,
#                    and the scanner's job is code scanning, not fuzzing.
FROM docker.io/library/debian:trixie
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git build-essential clang-19 llvm-19 libclang-rt-19-dev \
      meson ninja-build pkg-config python3 \
      gdb file xxd jq \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# 1) Reference build: libraries, CLI tools, and the full upstream test suite.
RUN CC=gcc meson setup /src/build /src \
      --buildtype=debugoptimized \
      -Dc_args="-g -fno-omit-frame-pointer" \
    && meson compile -C /src/build -j "$(nproc)"

ENV ASAN_OPTIONS=abort_on_error=1:detect_leaks=1:symbolize=1 \
    ASAN_SYMBOLIZER_PATH=/usr/lib/llvm-19/bin/llvm-symbolizer \
    UBSAN_OPTIONS=halt_on_error=1:print_stacktrace=1

# 2) Sanitizer build for reproducing and validating findings.
RUN CC=clang-19 meson setup /src/build-asan /src \
      --buildtype=plain \
      -Db_sanitize=address,undefined \
      -Db_lundef=false -Db_lto=false \
      '-Dc_args=-g -O1 -fno-omit-frame-pointer -fno-sanitize-recover=undefined' \
    && meson compile -C /src/build-asan -j "$(nproc)"

# meson >= 1.7 does not build the corpus custom target during compile even
# though the fuzz tests depend on it, so the replay would find no seeds; build
# it explicitly in both trees.
RUN ninja -C /src/build tests/fuzz/corpus.stamp \
    && ninja -C /src/build-asan tests/fuzz/corpus.stamp

# Smoke tests. The reference build runs the whole suite; the sanitizer build
# replays the seed corpus through the harnesses under ASan/UBSan. Failures are
# reported but never abort the image build.
RUN cd /src/build \
    && (timeout 20m meson test --no-rebuild --print-errorlogs --timeout-multiplier 10 \
        || echo "WARNING: faac tests reported failures or ran out of time")

RUN cd /src/build-asan \
    && (ASAN_OPTIONS=abort_on_error=1:detect_leaks=0:symbolize=1 \
          timeout 20m meson test --no-rebuild --print-errorlogs --suite fuzz --timeout-multiplier 10 \
        || echo "WARNING: faac ASan replay reported failures")