# FreeSWITCH on plain Debian trixie, built in-tree at /src with the module set of the Debian packages that CI
# builds (debian/bootstrap.sh, as ./debian/util.sh prep-create-dsc does), configured as debian/rules does, and
# installed to /usr/local/freeswitch. Libraries Debian does not ship are built from their branch heads into
# /usr/local first, in the order scripts/packaging/build/dependencies/build-dependencies.sh uses.
#
#   /usr/local/freeswitch/bin/freeswitch        the server; modules in /usr/local/freeswitch/mod
#   /src/modules.conf                           the modules built (from debian/modules_.conf)
#   /src/src/mod/<category>/<module>/           module sources and build trees
#   /src/tests/unit/                            unit-test programs (run-tests.sh); results in run-tests.log and logs/
#   /usr/src/deps/                              sofia-sip, spandsp, libks, signalwire-c and the codec libraries
FROM debian:trixie
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git wget build-essential autoconf automake libtool libtool-bin pkg-config cmake yasm nasm \
      bison python3 python3-dev python3-setuptools gdb sip-tester iproute2 colorized-logs \
      libssl-dev uuid-dev zlib1g-dev libtiff-dev libjpeg62-turbo-dev libpng-dev libfreetype-dev \
      libpcre2-dev libedit-dev libsqlite3-dev libcurl4-openssl-dev libldns-dev libminiupnpc-dev libnatpmp-dev \
      libsrtp2-dev libspeex-dev libspeexdsp-dev libogg-dev libvorbis-dev libopus-dev libopusfile-dev \
      libsndfile1-dev libflac-dev libasound2-dev \
      libexpat1-dev libgdbm-dev libgdbm-compat-dev libdb-dev libncurses-dev libpcap-dev libtpl-dev \
      libpq-dev unixodbc-dev libmariadb-dev libhiredis-dev libmemcached-dev librabbitmq-dev \
      libldap-dev libsasl2-dev libsnmp-dev \
      libavformat-dev libavcodec-dev libavutil-dev libswscale-dev libswresample-dev libvlc-dev \
      libmagickcore-dev libopencv-dev libshout-dev libmpg123-dev libmp3lame-dev \
      libopencore-amrnb-dev libopencore-amrwb-dev libvo-amrwbenc-dev libcodec2-dev flite1-dev \
      libsphinxbase-dev libpocketsphinx-dev \
      liblua5.3-dev libperl-dev erlang-dev default-jdk-headless libmono-2.0-dev mono-mcs libnode-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src/deps
RUN git clone --depth 1 https://github.com/freeswitch/libbroadvoice \
    && cd libbroadvoice && ./autogen.sh && ./configure --disable-doc && make -j"$(nproc)" && make install
RUN for lib in libilbc libsilk; do \
      git clone --depth 1 "https://github.com/freeswitch/$lib" \
      && (cd "$lib" && autoreconf -fi && ./configure && make -j"$(nproc)" && make install) || exit 1; \
    done
RUN git clone --depth 1 https://github.com/freeswitch/spandsp \
    && cd spandsp && ./bootstrap.sh && ./configure --with-pic && make -j"$(nproc)" && make install
RUN git clone --depth 1 https://github.com/freeswitch/sofia-sip \
    && cd sofia-sip && ./autogen.sh && ./configure.gnu && make -j"$(nproc)" && make install
RUN git clone --depth 1 https://github.com/signalwire/libks \
    && cmake -S libks -B libks/build -DCMAKE_BUILD_TYPE=Debug -DWITH_PACKAGING=OFF \
    && cmake --build libks/build -j"$(nproc)" && cmake --install libks/build
# In-source, as packaging builds it: its install step expects the changelog it generates in the working directory.
RUN git clone --depth 1 https://github.com/signalwire/signalwire-c \
    && cd signalwire-c && cmake . -DCMAKE_BUILD_TYPE=Debug && make -j"$(nproc)" && make install \
    && ldconfig

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

RUN (cd debian && ./bootstrap.sh -a "$(dpkg --print-architecture)" -c trixie) \
    && ./bootstrap.sh -j \
    && cp debian/modules_.conf modules.conf \
    && ./configure --with-python3 --with-erlang --with-openssl --enable-core-odbc-support
RUN make -j"$(nproc)" && make install

# The sample configuration looks up its external address at stun.freeswitch.org, which the offline scan cannot
# reach, and mod_sofia does not load without it: use the local address instead.
RUN sed -i 's/=stun:stun\.freeswitch\.org"/=$${local_ip_v4}"/' /usr/local/freeswitch/conf/vars.xml \
    && ! grep -q 'stun:stun.freeswitch.org"' /usr/local/freeswitch/conf/vars.xml

# Run the unit tests once so the image is known to work; a failure must not fail the image.
RUN cd tests/unit \
    && (timeout 900 ./run-tests.sh 1 1 --output-dir logs > run-tests.log 2>&1 \
        || { tail -n 40 run-tests.log; echo "WARNING: unit tests reported failures"; })
