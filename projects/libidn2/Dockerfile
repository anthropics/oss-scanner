FROM debian:stable

RUN cat /etc/os-release \
    && apt-get update -q \
    && apt-get install -y -q --no-install-recommends wget ca-certificates make gcc git autoconf automake libtool gettext autopoint gperf libunistring-dev gengetopt help2man texinfo gtk-doc-tools patch \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN GNULIB_URL=https://github.com/coreutils/gnulib.git \
    ./bootstrap --skip-po

RUN ./configure --enable-gcc-warnings && make -s -j"$(nproc)"

RUN make -j"$(nproc)" check || echo 'WARNING: test failures'
