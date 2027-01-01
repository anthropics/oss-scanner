FROM debian:stable

RUN cat /etc/os-release \
    && apt-get update -q \
    && apt-get install -y -q --no-install-recommends wget ca-certificates make gcc git patch autoconf automake libtool gettext autopoint gperf gengetopt help2man texinfo gtk-doc-tools libidn11-dev libntlm0-dev libgnutls28-dev libkrb5-dev \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN GNULIB_URL=https://github.com/coreutils/gnulib.git \
    ./bootstrap --skip-po

RUN ./configure --enable-gcc-warnings --with-gssapi-impl=mit \
    && make -s -j"$(nproc)"

RUN make -j"$(nproc)" check || echo 'WARNING: test failures'
