# OSS Scanner build for Conky (https://github.com/brndnmtthws/conky).
#
# Conky is a C++20 system monitor for X11, Wayland, terminals, files and HTTP. This builds two
# configurations, both with the optional features that upstream's Linux CI job enables (network
# clients, HTTP output, X11, Wayland, Lua bindings, media players):
#
#   /src/build       gcc, RelWithDebInfo: the `conky` binary and the Catch2 tests.
#   /src/build-asan  gcc, ASan + UBSan + _GLIBCXX_ASSERTIONS: the same targets.
#
# Xvfb, PulseAudio and sway are installed so the integration tests can run without a desktop.
FROM ubuntu:noble
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git build-essential cmake ninja-build pkg-config python3 gawk gperf \
      gdb valgrind file xxd netcat-openbsd curl \
      audacious-dev libaudclient-dev libcairo2-dev libcurl4-gnutls-dev libdbus-glib-1-dev \
      libfontconfig-dev libfreetype-dev libglib2.0-dev libharfbuzz-dev libical-dev libimlib2-dev \
      libircclient-dev libiw-dev liblua5.3-dev libmicrohttpd-dev libmysqlclient-dev \
      libncurses-dev libpango1.0-dev libpulse-dev librsvg2-dev libsystemd-dev libxml2-dev \
      libxmmsclient-dev \
      libwayland-bin libwayland-dev wayland-protocols \
      libx11-dev libxdamage-dev libxext-dev libxfixes-dev libxft-dev libxi-dev libxinerama-dev \
      libxnvctrl-dev libxrandr-dev \
      xvfb xauth x11-xserver-utils xfonts-base fonts-dejavu-core \
      pulseaudio pulseaudio-utils sway \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The feature set of upstream's Linux CI job. A missing dependency fails the configure step.
ARG CONKY_OPTIONS="-DBUILD_TESTING=ON -DCHECK_CODE_QUALITY=OFF -DUSE_CCACHE=OFF \
      -DBUILD_X11=ON -DBUILD_WAYLAND=ON \
      -DBUILD_CURL=ON -DBUILD_RSS=ON -DBUILD_IRC=ON -DBUILD_HTTP=ON -DBUILD_MYSQL=ON \
      -DBUILD_WLAN=ON -DBUILD_ICAL=ON -DBUILD_ICONV=ON -DBUILD_JOURNAL=ON \
      -DBUILD_AUDACIOUS=ON -DBUILD_XMMS2=ON -DBUILD_PULSEAUDIO=ON -DBUILD_NVIDIA=ON \
      -DBUILD_LUA_CAIRO=ON -DBUILD_LUA_CAIRO_XLIB=ON -DBUILD_LUA_IMLIB2=ON \
      -DBUILD_LUA_RSVG=ON -DBUILD_LUA_TEXT=ON"

# 1) Reference build.
RUN cmake -S /src -B /src/build -G Ninja $CONKY_OPTIONS \
      -DCMAKE_BUILD_TYPE=RelWithDebInfo \
      -DCMAKE_C_FLAGS="-g -fno-omit-frame-pointer" \
      -DCMAKE_CXX_FLAGS="-g -fno-omit-frame-pointer" \
    && cmake --build /src/build -j"$(nproc)"

# 2) Sanitizer build.
RUN cmake -S /src -B /src/build-asan -G Ninja $CONKY_OPTIONS \
      -DCMAKE_BUILD_TYPE=Debug \
      -DCMAKE_C_FLAGS="-g -O1 -fno-omit-frame-pointer -U_FORTIFY_SOURCE -fsanitize=address,undefined" \
      -DCMAKE_CXX_FLAGS="-g -O1 -fno-omit-frame-pointer -U_FORTIFY_SOURCE -fsanitize=address,undefined -D_GLIBCXX_ASSERTIONS" \
    && ASAN_OPTIONS=detect_leaks=0 cmake --build /src/build-asan -j"$(nproc)"

# Run the tests so we know the image works, without letting a failing test abort the build. The X11
# tests only run when CONKY_TEST_X11_DISPLAY names an isolated X server; -noreset is required.
RUN printf '%s\n' '#!/bin/sh' \
      '# usage: conky-ctest <build directory> [ctest arguments]' \
      'dir=$1; shift' \
      'export ASAN_OPTIONS="${ASAN_OPTIONS:-detect_leaks=0}"' \
      'exec xvfb-run -a -s "-screen 0 800x600x24 -noreset" sh -c '"'"'CONKY_TEST_X11_DISPLAY="$DISPLAY" exec ctest --test-dir "$0" --output-on-failure --timeout 300 "$@"'"'"' "$dir" "$@"' \
      > /usr/local/bin/conky-ctest \
    && chmod +x /usr/local/bin/conky-ctest \
    && (conky-ctest /src/build || echo "WARNING: ctest reported failures") \
    && (conky-ctest /src/build-asan || echo "WARNING: ctest (asan) reported failures")
