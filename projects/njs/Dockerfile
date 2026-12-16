# OSS Scanner build for njs (NGINX JavaScript).
#
# Produces four ready-to-run builds so an offline agent can test both the
# standalone runtime and the NGINX HTTP/Stream modules with and without
# sanitizers:
#   /src/build             njs CLI and unit tests (clang, -g -O1, QuickJS)
#   /src/build-asan        njs CLI and unit tests (clang, ASan + UBSan +
#                          NJS_DEBUG_MEMORY, QuickJS with ASan)
#   /opt/nginx/objs/nginx  reference NGINX + ngx_http_js_module &
#                          ngx_stream_js_module (QuickJS)
#   /opt/nginx-asan/objs/nginx
#                          sanitized NGINX + ngx_http_js_module &
#                          ngx_stream_js_module (clang, ASan, debug allocators,
#                          QuickJS with ASan)
#
# External sources needed offline (/opt/quickjs, /opt/quickjs-asan, /opt/nginx,
# /opt/nginx-asan, /opt/nginx-tests) are fetched and built here.
FROM docker.io/library/ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates clang curl expect gdb git \
      libclang-rt-dev libedit-dev libio-socket-ssl-perl libpcre2-dev \
      libssl-dev libtest-harness-perl libxml2-dev libxslt1-dev llvm \
      openssl perl pkg-config procps python3 zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

# Build QuickJS static libraries (reference and ASan-instrumented).
RUN git clone --depth=1 https://github.com/bellard/quickjs.git /opt/quickjs \
 && cp -a /opt/quickjs /opt/quickjs-asan \
 && CFLAGS="-fPIC -fno-omit-frame-pointer" \
      make -C /opt/quickjs -j"$(nproc)" CONFIG_CLANG=y libquickjs.a \
 && CFLAGS="-fPIC" \
      make -C /opt/quickjs-asan -j"$(nproc)" CONFIG_CLANG=y CONFIG_ASAN=y libquickjs.a

# Fetch NGINX mainline and the Test::Nginx Perl harness for offline module tests.
RUN git clone --depth=1 https://github.com/nginx/nginx.git /opt/nginx \
 && cp -a /opt/nginx /opt/nginx-asan \
 && git clone --depth=1 https://github.com/nginx/nginx-tests.git /opt/nginx-tests

# Scanner contract: the njs checkout lives at /src.
COPY . /src
WORKDIR /src

# 1) Reference standalone build (/src/build) and ASan+UBSan standalone build (/src/build-asan).
#    detect_leaks=0 is set during `docker build` because unprivileged build containers lack ptrace.
RUN ASAN_OPTIONS=detect_leaks=0:detect_odr_violation=0:report_globals=0 \
    ./configure \
      --cc=clang \
      --cc-opt="-g -O1 -fno-omit-frame-pointer -I/opt/quickjs" \
      --ld-opt="-L/opt/quickjs" \
      --with-quickjs \
 && make -j"$(nproc)" njs unit_test lib_test \
 && grep -q '^#define NJS_HAVE_QUICKJS  1' /src/build/njs_auto_config.h

RUN ASAN_OPTIONS=detect_leaks=0:detect_odr_violation=0:report_globals=0 \
    ./configure \
      --build-dir=build-asan \
      --no-root-makefile \
      --cc=clang \
      --debug=YES \
      --debug-memory=YES \
      --address-sanitizer=YES \
      --cc-opt="-O1 -fsanitize=undefined -fno-sanitize=function,pointer-overflow -I/opt/quickjs-asan" \
      --ld-opt="-fsanitize=undefined -L/opt/quickjs-asan" \
      --with-quickjs \
 && make -f build-asan/Makefile -j"$(nproc)" njs unit_test lib_test \
 && grep -q '^#define NJS_HAVE_QUICKJS  1' /src/build-asan/njs_auto_config.h

# 2) NGINX builds (reference in /opt/nginx, ASan + debug memory in /opt/nginx-asan)
#    with ngx_http_js_module and ngx_stream_js_module statically linked.
RUN NGINX_COMMON_OPTS="\
      --prefix=/tmp/nginx \
      --with-debug \
      --with-compat \
      --with-threads \
      --with-http_ssl_module \
      --with-http_v2_module \
      --with-http_v3_module \
      --with-http_realip_module \
      --with-http_addition_module \
      --with-http_sub_module \
      --with-http_dav_module \
      --with-http_gunzip_module \
      --with-http_gzip_static_module \
      --with-http_auth_request_module \
      --with-http_secure_link_module \
      --with-http_slice_module \
      --with-http_stub_status_module \
      --with-stream \
      --with-stream_ssl_module \
      --with-stream_ssl_preread_module \
      --with-stream_realip_module \
      --add-module=/src/nginx" \
 && cd /opt/nginx \
 && ./auto/configure $NGINX_COMMON_OPTS \
      --with-cc=clang \
      --with-cc-opt="-g -O1 -fno-omit-frame-pointer -I/opt/quickjs" \
      --with-ld-opt="-L/opt/quickjs" \
 && make -j"$(nproc)" \
 && grep -q '^#define NJS_HAVE_QUICKJS  1' /opt/nginx/objs/njs/njs_auto_config.h \
 && echo 'leak:ngx_event_process_init' > /opt/nginx-asan/lsan_suppressions.txt \
 && cd /opt/nginx-asan \
 && ASAN_OPTIONS=detect_leaks=0:detect_odr_violation=0:report_globals=0 \
    ./auto/configure $NGINX_COMMON_OPTS \
      --with-cc=clang \
      --with-cc-opt="-g -O0 -fno-omit-frame-pointer -DNJS_DEBUG_MEMORY=1 -DNGX_DEBUG_PALLOC=1 -DNGX_DEBUG_MALLOC=1 -fsanitize=address -fsanitize-address-use-after-scope -I/opt/quickjs-asan" \
      --with-ld-opt="-fsanitize=address -L/opt/quickjs-asan" \
 && make -j"$(nproc)" \
 && grep -q '^#define NJS_HAVE_QUICKJS  1' /opt/nginx-asan/objs/njs/njs_auto_config.h

# Allow an unprivileged user (`nobody`) to read /src and /opt so Test::Nginx
# (whose master drops from root to nobody inside a 0700 tempdir) and fs tests
# behave identically to CI.
RUN chmod -R a+rX /src /opt/quickjs /opt/quickjs-asan /opt/nginx /opt/nginx-asan /opt/nginx-tests

# Run smoke tests in the sanitizer builds without failing image creation on non-build flakes.
RUN runuser -u nobody -- env \
      ASAN_OPTIONS=detect_leaks=0:detect_odr_violation=0:report_globals=0 \
      UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1 \
      make -f /src/build-asan/Makefile unit_test lib_test js_test \
      || echo "WARNING: standalone sanitizer tests reported failures"

RUN runuser -u nobody -- env \
      ASAN_OPTIONS=detect_leaks=0:detect_odr_violation=0:report_globals=0 \
      TEST_NGINX_BINARY=/opt/nginx-asan/objs/nginx \
      TEST_NGINX_GLOBALS_HTTP='js_engine qjs;' \
      TEST_NGINX_GLOBALS_STREAM='js_engine qjs;' \
      prove -I /opt/nginx-tests/lib /src/nginx/t/js.t /src/nginx/t/js_fetch.t /src/nginx/t/stream_js.t \
      || echo "WARNING: nginx smoke tests reported failures"

ENV ASAN_OPTIONS=detect_odr_violation=0:report_globals=0:abort_on_error=1:symbolize=1 \
    LSAN_OPTIONS=suppressions=/opt/nginx-asan/lsan_suppressions.txt \
    UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1
