# librelp build for Anthropic OSS Scanner.
#
# Base: the rsyslog CI development image (Ubuntu 26.04, clang-21). It holds
# the GnuTLS and OpenSSL development packages, Python 3 and the autotools
# that librelp's own CI uses.
#
# Result: one in-tree build at /src with
#   - ASan + UBSan (unsigned-integer-overflow left out: transaction number
#     wrap-around is intended and tested),
#   - both TLS drivers (GnuTLS and OpenSSL) in one library,
#   - the static library, so the white-box tests under tests/ build too, and
#   - the testbench helpers tests/receive and tests/send, which are the
#     quickest reproducer templates (a RELP server and client in a few lines).
FROM docker.io/rsyslog/rsyslog_dev_base_ubuntu:26.04

ENV CC=clang-21 \
    CFLAGS="-g -O1 -fno-omit-frame-pointer -fstack-protector -D_FORTIFY_SOURCE=2 -fsanitize=address,undefined -fno-sanitize-recover=undefined -fno-sanitize=function -fno-color-diagnostics" \
    LDFLAGS="-fsanitize=address,undefined -fno-sanitize=function" \
    ASAN_OPTIONS="detect_leaks=0:abort_on_error=1:symbolize=1" \
    UBSAN_OPTIONS="print_stacktrace=1:halt_on_error=1" \
    LSAN_OPTIONS="detect_leaks=0"

# Scanner contract: the repository is the build context and lives at /src.
# The base image runs as the unprivileged "rsyslog" user.
USER root
COPY --chown=rsyslog:rsyslog . /src
USER rsyslog
WORKDIR /src

RUN autoreconf -fvi \
    && ./configure --enable-debug --enable-tls --enable-tls-openssl --disable-valgrind \
    && make -j"$(nproc)"

# Build the test programs without running the suite.
RUN make -j"$(nproc)" check TESTS=""

# Smoke tests: plain RELP, oversize frames, session limits, both TLS drivers
# with anonymous, certificate and fingerprint authentication. A failing test
# must not abort the image build; tests/test-suite.log keeps the details.
RUN make check -j2 TESTS=" \
      basic.sh long-msg.sh receive-emptyconnect.sh oversize-msg-abort-errmsg.sh \
      session-limits.sh tls-basic.sh tls-basic-anon.sh tls-basic-certvalid.sh \
      tls-basic-fingerprint.sh tls-certvalid-untrusted.sh tls-client-auth-no-cert.sh" \
    || (echo "WARNING: librelp smoke tests reported failures"; cat tests/test-suite.log || true)

# The base image still lists the home:rgerhards OBS apt repository, whose
# signing key has expired; that breaks any later apt-get update. Everything
# needed from it is already installed, so drop the list.
USER root
RUN rm -f /etc/apt/sources.list.d/home:rgerhards.list
USER rsyslog
