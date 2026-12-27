FROM rust:1-slim-trixie

ENV CC=clang \
    CXX=clang++ \
    CARGO_HTTP_MULTIPLEXING=false

RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        clang \
        cmake \
        curl \
        git \
        glslang-tools \
        libavcodec-dev \
        libavformat-dev \
        libavutil-dev \
        libclang-rt-dev \
        libcurl4-openssl-dev \
        libdbus-1-dev \
        libfreetype-dev \
        libglew-dev \
        libnotify-dev \
        libogg-dev \
        libopus-dev \
        libopusfile-dev \
        libpng-dev \
        libpulse-dev \
        libsdl2-dev \
        libsqlite3-dev \
        libssl-dev \
        libswresample-dev \
        libswscale-dev \
        libvulkan-dev \
        libwavpack-dev \
        libx264-dev \
        ninja-build \
        pkg-config \
        python3 \
        spirv-tools \
        xz-utils \
        zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN git submodule update --init --depth 1 -- ddnet-libs \
    && cargo fetch --locked

ENV CARGO_NET_OFFLINE=true

RUN cmake -S . -B build -G Ninja \
        -DCMAKE_BUILD_TYPE=RelWithDebInfo \
        -DCMAKE_C_FLAGS="-fno-omit-frame-pointer" \
        -DCMAKE_CXX_FLAGS="-fno-omit-frame-pointer" \
        -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
        -DCLIENT=ON -DSERVER=ON -DTOOLS=ON \
        -DPREFER_BUNDLED_LIBS=OFF -DDOWNLOAD_GTEST=ON \
    && cmake --build build --parallel "$(nproc)" --target everything testrunner

RUN cmake --build build --target run_tests || echo "WARNING: BestClient tests failed. Review the test output above."
