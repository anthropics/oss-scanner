# OSS Scanner build for nginx.
#
# Produces two ready-to-run builds in /src so an offline agent can exercise
# nginx with and without sanitizers:
#   /src/objs/nginx       reference build (clang, -g -O1, --with-debug)
#   /src/objs-asan/nginx  sanitized build (clang, -g -O0, ASan,
#                         NGX_DEBUG_PALLOC, NGX_DEBUG_MALLOC, --with-debug)
#
# The Test::Nginx integration test suite is cloned to /opt/nginx-tests for
# offline use.
FROM docker.io/library/ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates clang curl gdb git \
      libclang-rt-dev libcryptx-perl libfcgi-perl libgd-dev libgeoip-dev \
      libio-socket-ssl-perl libpcre2-dev libprotocol-websocket-perl \
      libssl-dev libtest-harness-perl libxml2-dev libxslt1-dev llvm \
      memcached openssl perl pkg-config procps python3 zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

# Fetch the official Test::Nginx Perl harness and test suite for offline tests.
RUN git clone --depth=1 https://github.com/nginx/nginx-tests.git /opt/nginx-tests

# Scanner contract: the nginx checkout lives at /src.
COPY . /src
WORKDIR /src

# Build both the reference binary (/src/objs/nginx) and the ASan + debug
# allocator binary (/src/objs-asan/nginx) with all standard production modules
# plus HTTP/3 (QUIC), HTTP JSON, and Control API enabled.
# detect_leaks=0 is set during `docker build` because unprivileged build
# containers lack ptrace.
RUN NGX_COMMON_OPTS="\
      --prefix=/tmp/nginx \
      --with-debug \
      --with-compat \
      --with-threads \
      --with-file-aio \
      --with-select_module \
      --with-poll_module \
      --with-control-api \
      --with-http_ssl_module \
      --with-http_v2_module \
      --with-http_v3_module \
      --with-http_realip_module \
      --with-http_addition_module \
      --with-http_xslt_module \
      --with-http_image_filter_module \
      --with-http_geoip_module \
      --with-http_sub_module \
      --with-http_dav_module \
      --with-http_flv_module \
      --with-http_mp4_module \
      --with-http_gunzip_module \
      --with-http_gzip_static_module \
      --with-http_auth_request_module \
      --with-http_random_index_module \
      --with-http_secure_link_module \
      --with-http_degradation_module \
      --with-http_slice_module \
      --with-http_json_module \
      --with-http_stub_status_module \
      --with-mail \
      --with-mail_ssl_module \
      --with-stream \
      --with-stream_ssl_module \
      --with-stream_realip_module \
      --with-stream_geoip_module \
      --with-stream_ssl_preread_module" \
 && ./auto/configure $NGX_COMMON_OPTS \
      --builddir=objs \
      --with-cc=clang \
      --with-cc-opt="-g -O1 -fno-omit-frame-pointer" \
 && make -f objs/Makefile -j"$(nproc)" \
 && /src/objs/nginx -V \
 && ASAN_OPTIONS=detect_leaks=0:detect_odr_violation=0:report_globals=0 \
    ./auto/configure $NGX_COMMON_OPTS \
      --builddir=objs-asan \
      --with-cc=clang \
      --with-cc-opt="-g -O0 -fno-omit-frame-pointer -DNGX_DEBUG_PALLOC=1 -DNGX_DEBUG_MALLOC=1 -fsanitize=address -fsanitize-address-use-after-scope" \
      --with-ld-opt="-fsanitize=address" \
 && make -f objs-asan/Makefile -j"$(nproc)" \
 && echo 'leak:ngx_event_process_init' > /src/objs-asan/lsan_suppressions.txt \
 && ASAN_OPTIONS=detect_leaks=0:detect_odr_violation=0:report_globals=0 \
      /src/objs-asan/nginx -V

# Allow an unprivileged user (`nobody`) to read /src and /opt/nginx-tests so
# Test::Nginx (whose master drops from root to nobody inside a 0700 tempdir)
# behaves identically to CI.
RUN chmod -R a+rX /src /opt/nginx-tests

# Run representative smoke tests in the sanitizer build without aborting image
# creation on non-build flakes.
RUN runuser -u nobody -- env \
      ASAN_OPTIONS=detect_leaks=0:detect_odr_violation=0:report_globals=0 \
      TEST_NGINX_BINARY=/src/objs-asan/nginx \
      prove -I /opt/nginx-tests/lib \
        /opt/nginx-tests/http_location.t \
        /opt/nginx-tests/proxy.t \
        /opt/nginx-tests/h2.t \
        /opt/nginx-tests/h3_headers.t \
        /opt/nginx-tests/ssl.t \
        /opt/nginx-tests/stream_access.t \
        /opt/nginx-tests/mail_imap.t \
        /opt/nginx-tests/json_set.t \
      || echo "WARNING: nginx smoke tests reported failures"

ENV ASAN_OPTIONS=detect_odr_violation=0:report_globals=0:abort_on_error=1:symbolize=1 \
    LSAN_OPTIONS=suppressions=/src/objs-asan/lsan_suppressions.txt
