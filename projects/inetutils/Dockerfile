FROM debian:stable

RUN cat /etc/os-release \
    && apt-get update -q \
    && apt-get install -qy --no-install-recommends wget git ca-certificates netbase gcc make patch autoconf automake bison m4 texinfo help2man libncurses-dev net-tools procps \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN GNULIB_URL=https://github.com/coreutils/gnulib.git \
    ./bootstrap --skip-po

RUN ./configure --enable-gcc-warnings \
    && make -s -j"$(nproc)"

RUN make -j"$(nproc)" check || echo 'WARNING: test failures'
