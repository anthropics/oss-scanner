FROM debian:stable

RUN cat /etc/os-release \
    && apt-get update -q \
    && apt-get install -qy --no-install-recommends autoconf automake libtool make git ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN GNULIB_URL=https://github.com/coreutils/gnulib.git \
    ./bootstrap

RUN ./configure --enable-gcc-warnings && make -s -j"$(nproc)"

RUN make -j"$(nproc)" check || echo 'WARNING: test failures'
