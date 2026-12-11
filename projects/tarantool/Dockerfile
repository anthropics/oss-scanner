# Builds Tarantool from the checkout provided by the scanner.

FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates \
      git \
      build-essential \
      clang \
      libclang-rt-18-dev \
      cmake \
      ninja-build \
      autoconf \
      automake \
      libtool \
      zlib1g-dev \
      libreadline-dev \
      libncurses-dev \
      libssl-dev \
      libunwind-dev \
      libicu-dev \
      python3 \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src
RUN git config --global --add safe.directory /src \
 && git submodule update --init --recursive

RUN cmake -S . -B build -G Ninja \
      -DCMAKE_BUILD_TYPE=Debug \
      -DENABLE_ASAN=ON \
      -DCMAKE_C_COMPILER=clang \
      -DCMAKE_CXX_COMPILER=clang++ \
      -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
RUN cmake --build build --parallel --target tarantool

CMD ["bash"]
