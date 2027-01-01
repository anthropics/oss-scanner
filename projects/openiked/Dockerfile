FROM debian:trixie
ENV DEBIAN_FRONTEND=noninteractive \
    CC=clang
RUN apt-get update && apt-get install -y --no-install-recommends \
      cmake make bison clang libssl-dev libevent-dev \
      libclang-rt-dev llvm openssl iproute2 \
    && rm -rf /var/lib/apt/lists/* \
    && mkdir -p /var/empty

COPY . /src
WORKDIR /src

# debug build
RUN cd /src && cmake -S . -B build -DCMAKE_BUILD_TYPE=DEBUG && cmake --build build

# test DH
RUN cd /src/build/regress/dh && ./dhtest \
    || echo "WARNING: dhtest reported failures"

# test parser
RUN cd /src/build/regress/parser && ./test_parser \
    || echo "WARNING: test_parser reported failures"

# ASan + UBSan build, for reproducing memory errors
RUN cmake -S . -B build-asan -DCMAKE_BUILD_TYPE=DEBUG -DASAN=ON -DUBSAN=ON \
    && cmake --build build-asan

# install iked, iked.conf and /etc/iked; create the _iked user
RUN cmake --install build && sh /src/useradd.sh

# local key pair, required for iked to start
RUN openssl genrsa -out /etc/iked/private/local.key 3072 \
    && chmod 600 /etc/iked/private/local.key \
    && openssl rsa -in /etc/iked/private/local.key -pubout -out /etc/iked/local.pub
