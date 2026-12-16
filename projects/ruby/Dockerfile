# CRuby.
#
# /src                      the ruby/ruby checkout
# /build/default            default build, installed at /opt/ruby
# /build/asan               AddressSanitizer build (clang), installed at /opt/ruby-asan
# /opt/security-policy.md   copy of https://www.ruby-lang.org/en/security/
#
# Rebuild after a patch:   make -C /build/default -j"$(nproc)" install
# Run tests from a build directory:
#   make test-all TESTS='ruby/test_string.rb'
#   make test-spec SPECOPTS='/src/spec/ruby/core/string/'
#   make btest
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

# Same packages as ruby/ruby's Ubuntu CI, plus clang and its sanitizer runtime for the ASAN build, and gdb.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git build-essential clang libclang-rt-18-dev autoconf ruby pkg-config gdb \
      libssl-dev libyaml-dev zlib1g-dev libffi-dev libgmp-dev \
    && rm -rf /var/lib/apt/lists/*

# YJIT needs rustc 1.58+, ZJIT 1.85+; Ubuntu's rustc is too old for ZJIT.
RUN curl -fsSL https://sh.rustup.rs | sh -s -- -y --profile minimal
ENV PATH=/root/.cargo/bin:$PATH

COPY . /src
WORKDIR /src

RUN ./autogen.sh

# Default build, as users get it: /opt/ruby/bin/ruby
RUN mkdir -p /build/default && cd /build/default \
    && /src/configure -C --disable-install-doc --prefix=/opt/ruby \
    && make prepare-gems \
    && make -j"$(nproc)" \
    && make install

# AddressSanitizer build, configured as in ruby/ruby's CI: /opt/ruby-asan/bin/ruby
RUN mkdir -p /build/asan && cd /build/asan \
    && /src/configure -C --disable-install-doc --prefix=/opt/ruby-asan \
         CC=clang cflags="-fsanitize=address -fno-omit-frame-pointer" cppflags=-DUSE_MN_THREADS=0 \
    && make -j"$(nproc)" \
    && make install

# Smoke test; a failure here should not abort the image.
RUN cd /build/default && (make test || echo "WARNING: make test reported failures")
RUN /opt/ruby-asan/bin/ruby -v -e 'puts "asan build ok"' || echo "WARNING: asan ruby did not run"

# The scan runs offline, so keep a copy of the published security policy.
RUN curl -fsSL -o /opt/security-policy.md \
      https://raw.githubusercontent.com/ruby/www.ruby-lang.org/master/en/security/index.md \
    || echo "WARNING: could not fetch the security policy"
