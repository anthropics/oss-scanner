FROM debian:stable

RUN cat /etc/os-release \
    && apt-get update -q \
    && apt-get install -qy --no-install-recommends make git wget ca-certificates autoconf automake libtool gettext autopoint cvs texinfo help2man gtk-doc-tools gengetopt graphviz mono-mcs gperf patch \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN GNULIB_URL=https://github.com/coreutils/gnulib.git \
    ./bootstrap --skip-po

RUN ./configure --enable-gcc-warnings && make -s -j"$(nproc)"

RUN make -j"$(nproc)" check || echo 'WARNING: test failures'
