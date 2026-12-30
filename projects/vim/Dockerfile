# Vim, built the way the "Linux ASan" job of Vim's own CI builds it
# (.github/workflows/ci-linux_asan.yml and .github/actions/build_vim_on_linux):
# huge features, all language interfaces (Lua 5.1), Clang from apt.llvm.org, and
# AddressSanitizer + UndefinedBehaviorSanitizer.
FROM ubuntu:26.04

ARG CLANG_VER=23
ARG LUA_VER=5.1

ENV DEBIAN_FRONTEND=noninteractive \
    CC=clang \
    TERM=xterm \
    DISPLAY=:99 \
    NO_AT_BRIDGE=1 \
    GTK_A11Y=none \
    GDK_DEBUG=no-portals

# Same package set as the CI "Install packages" step for features=huge.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git make jq python3 procps \
      gettext x11-utils xvfb xauth desktop-file-utils libtool-bin locales-all \
      libgtk-3-dev libgtk-3-bin libncurses-dev libxt-dev \
      libegl-mesa0 libegl1 libegl1-mesa-dev libepoxy-dev \
      libwayland-egl1 libwayland-client0 libwayland-cursor0 wl-clipboard wayland-utils \
      autoconf gdb libcanberra-dev libperl-dev python3-dev \
      liblua${LUA_VER}-dev lua${LUA_VER} ruby-dev tcl-dev cscope \
      libsodium-dev attr libattr1-dev \
    && rm -rf /var/lib/apt/lists/*

# Clang from apt.llvm.org, as in the CI "Install clang" step.
RUN . /etc/os-release \
    && curl -fsSL https://apt.llvm.org/llvm-snapshot.gpg.key -o /usr/share/keyrings/llvm-archive-keyring.asc \
    && printf 'Types: deb\nURIs: https://apt.llvm.org/%s/\nSuites: llvm-toolchain-%s-%s\nComponents: main\nSigned-By: /usr/share/keyrings/llvm-archive-keyring.asc\n' \
         "${VERSION_CODENAME}" "${VERSION_CODENAME}" "${CLANG_VER}" > /etc/apt/sources.list.d/llvm-toolchain.sources \
    && apt-get update && apt-get install -y --no-install-recommends clang-${CLANG_VER} llvm-${CLANG_VER} libclang-rt-${CLANG_VER}-dev \
    && update-alternatives --install /usr/bin/clang clang /usr/bin/clang-${CLANG_VER} 100 \
    && update-alternatives --install /usr/bin/llvm-symbolizer llvm-symbolizer /usr/bin/llvm-symbolizer-${CLANG_VER} 100 \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Sanitizer settings from the CI "Set up environment" step. Sanitizer reports are
# written to /src/logs/{asan,ubsan}.<pid>; unset log_path to get them on stderr.
ENV SANITIZER_CFLAGS="-g -O0 -DABORT_ON_INTERNAL_ERROR -DEXITFREE -fsanitize-recover=all -fsanitize=address -fsanitize=undefined -fno-omit-frame-pointer" \
    LEAK_CFLAGS=-DEXITFREE \
    LOG_DIR=/src/logs \
    ASAN_OPTIONS=print_stacktrace=1:log_path=/src/logs/asan \
    UBSAN_OPTIONS=print_stacktrace=1:log_path=/src/logs/ubsan \
    LSAN_OPTIONS=suppressions=/src/src/testdir/lsan-suppress.txt

# Configure and build as CI does (including its warning flags and -Werror).
# Produces /src/src/vim.
RUN mkdir -p "${LOG_DIR}" \
    && ./configure --with-features=huge --enable-fail-if-missing \
         --enable-perlinterp=yes --enable-pythoninterp=no --enable-python3interp=yes \
         --enable-rubyinterp=yes --enable-luainterp=yes --enable-tclinterp=yes \
    && sed -i -f ci/config.mk.sed src/auto/config.mk \
    && sed -i -f ci/config.mk.clang.sed src/auto/config.mk \
    && sed -i -f ci/config.mk.clang-12.sed src/auto/config.mk \
    && make -j"$(nproc)"

# CI "Check version" step: make sure the binary runs and all huge features work.
RUN src/vim --version \
    && src/vim -u NONE -i NONE --not-a-term -esNX -V1 -S ci/if_ver-1.vim -c quit \
    && src/vim -u NONE -i NONE --not-a-term -esNX -V1 -S ci/if_ver-2.vim -c quit \
    && src/vim -u NONE -i NONE --not-a-term -esNX -V1 \
         -c "let g:required=['gettext', 'sodium', 'sound', 'perl', 'python3', 'lua', 'ruby', 'tcl']" \
         -S ci/if_feat_check.vim -c quit

# Smoke test only; do not fail the build on test failures. The test suite needs an
# X server on $DISPLAY: start one with `Xvfb :99 -screen 0 1024x768x24 &`, then e.g.
# `make -C src/testdir test_textprop` or the full CI run `make scripttests test_libvterm`.
RUN (Xvfb :99 -screen 0 1024x768x24 >/dev/null 2>&1 &) \
    && sleep 2 \
    && (make -C src/testdir test_arglist test_modeline test_spell \
        || echo "WARNING: smoke tests reported failures") \
    && rm -f "${LOG_DIR}"/*

# Vim is not installed, so point it at the runtime files in the checkout
# (defaults.vim, filetype plugins, syntax files).
ENV VIMRUNTIME=/src/runtime
