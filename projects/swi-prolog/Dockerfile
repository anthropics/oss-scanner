# SWI-Prolog (development branch).
#
# /src                    the swipl-devel checkout, packages/* are git submodules
# /src/build              default build (RelWithDebInfo); `swipl` on PATH is build/src/swipl
# /src/build.asan         AddressSanitizer build (gcc); `swipl-asan` on PATH
# /opt/test-baseline.log  ctest output of the unpatched default build
#
# Both binaries run from their build directory; there is no install step. Prolog libraries in the build directories
# are links to the sources. Rebuild after a patch: ninja -C /src/build; ninja -C /src/build.asan
FROM debian:trixie

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    SDL_VIDEODRIVER=dummy \
    SDL_AUDIO_DRIVER=dummy

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git build-essential gdb \
      cmake ninja-build pkg-config python3 libpython3-dev \
      libncurses-dev libgmp-dev libssl-dev zlib1g-dev libarchive-dev \
      libossp-uuid-dev libdb-dev libpcre2-dev libyaml-dev libutf8proc-dev \
      unixodbc-dev redis-server openssl \
      libsdl3-dev libsdl3-image-dev libcairo2-dev libpango1.0-dev librsvg2-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# The scanner's clone is not recursive. Only packages/ is needed. Packages have submodules too: libedit holds our own
# copy of libedit, which is used instead of the one from Debian (SYSTEM_LIBEDIT=OFF).
RUN git config --global --add safe.directory '*' \
    && git submodule update --init --recursive --depth 1 --jobs 8 -- packages

# Default build, as distributions ship it, with debug info. Java (JPL) and the documentation are left out.
RUN cmake -S /src -B /src/build -G Ninja \
      -DCMAKE_BUILD_TYPE=RelWithDebInfo \
      -DCMAKE_C_FLAGS=-fno-omit-frame-pointer \
      -DSYSTEM_LIBEDIT=OFF -DSWIPL_PACKAGES_JAVA=OFF -DINSTALL_DOCUMENTATION=OFF \
    && cmake --build /src/build

# AddressSanitizer build, using gcc: clang 19 crashes on pl-wam.c with -fsanitize=address. Leak checking is off: Prolog does not reclaim all memory on exit. Tcmalloc must be off.
# The build runs the new swipl to compile the library, hence ASAN_OPTIONS and the stack limit.
ENV ASAN_OPTIONS=detect_leaks=0:allocator_may_return_null=1
RUN ulimit -s unlimited \
    && cmake -S /src -B /src/build.asan -G Ninja \
      -DCMAKE_BUILD_TYPE=Sanitize -DUSE_TCMALLOC=OFF \
      -DSYSTEM_LIBEDIT=OFF -DSWIPL_PACKAGES_JAVA=OFF -DINSTALL_DOCUMENTATION=OFF \
    && cmake --build /src/build.asan

# Use wrappers: a symbolic link with another name does not find the plugins in the build directory. The test checks that
# both run and load a plugin.
RUN printf '#!/bin/sh\nexec /src/build/src/swipl "$@"\n' > /usr/local/bin/swipl \
    && printf '#!/bin/sh\nexec /src/build.asan/src/swipl "$@"\n' > /usr/local/bin/swipl-asan \
    && chmod +x /usr/local/bin/swipl /usr/local/bin/swipl-asan \
    && for p in swipl swipl-asan; do \
         out="$($p -g 'use_module(library(sgml)),open_string("<a>x</a>",S),load_structure(stream(S),D,[]),print(D)' \
                   -t halt < /dev/null 2>&1)"; \
         echo "$p: $out"; test "$out" = '[element(a,[],[x])]' || exit 1; \
       done

# Keep the test results of the default build, to tell old failures from regressions. Failures do not abort the image.
RUN cd /src/build \
    && (ctest -j"$(nproc)" --timeout 600 --output-on-failure > /opt/test-baseline.log 2>&1 \
        || echo "WARNING: ctest reported failures, see /opt/test-baseline.log"); \
    tail -n 15 /opt/test-baseline.log
