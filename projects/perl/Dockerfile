# Perl 5 (perl5 blead).
#
# /src                      the Perl/perl5 checkout; edit only here, never through a build tree
# /build/default            default threaded build, installed at /opt/perl (first on PATH)
# /build/asan               AddressSanitizer build, threaded, no -DDEBUGGING (clang), installed at /opt/perl-asan
# /build/asan-debug         AddressSanitizer + -DDEBUGGING build, unthreaded (clang), installed at /opt/perl-asan-debug
# /usr/bin/perl             Debian's packaged perl, a released version; not the code under test
# /opt/test-baseline.log    test suite output of the unpatched default build
# /opt/supported-releases.txt  latest release tag of the two newest stable series when the image was built
# /src/pod/perlsecpolicy.pod  the security policy; read it before reporting
#
# The build trees are -Dmksymlinks trees over /src, so an edit in /src is picked up by a rebuild. A file added to
# /src needs a symlink in each build tree (ln -s /src/path /build/NAME/path).
# Rebuild after a patch, for NAME in default, asan, asan-debug:
#   make -C /build/NAME -j"$(nproc)" test_prep && make -C /build/NAME install
# Run tests from a build directory:
#   ./perl t/harness op/pack.t ../dist/Data-Dumper/t/dumper.t   (paths relative to t/)
#   cd t && ./perl -I../lib op/sprintf.t
# perl5's CI also runs ASAN with -Accflags=-DPURIFY (no arenas, every SV body malloc'd); reconfigure a copy of
# /build/asan with that option if a bug may be hidden by the arenas.
FROM debian:13

# detect_leaks=0 as in perl5's CI (GH #19189); allocator_may_return_null=1 so that a huge allocation fails with perl's
# own "Out of memory!" instead of an AddressSanitizer allocation-size-too-big report.
ENV DEBIAN_FRONTEND=noninteractive \
    PERL_SKIP_TTY_TEST=1 \
    ASAN_OPTIONS=detect_leaks=0:allocator_may_return_null=1

# Same system libraries as perl5's Linux CI (for GDBM_File and DB_File), plus clang for the ASAN builds, llvm for
# llvm-symbolizer (so ASAN reports have function names and line numbers), gdb, and a few locales for the
# locale-dependent code paths.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git build-essential clang llvm libclang-rt-19-dev gdb less locales \
      libgdbm-dev libgdbm-compat-dev libdb-dev \
    && rm -rf /var/lib/apt/lists/* \
    && printf '%s\n' 'en_US.UTF-8 UTF-8' 'en_US ISO-8859-1' 'de_DE.UTF-8 UTF-8' 'tr_TR.UTF-8 UTF-8' \
         'ja_JP.UTF-8 UTF-8' > /etc/locale.gen \
    && locale-gen

COPY . /src
WORKDIR /src

# Default build, as distributions ship it: threaded, optimised, with debug info.
# -Dusedevel is needed for blead; -Uversiononly also installs the plain `perl` name.
RUN mkdir -p /build/default && cd /build/default \
    && /src/Configure -des -Dmksymlinks -Dusedevel -Uversiononly -Dusethreads \
         -Doptimize='-O2 -g -fno-omit-frame-pointer' -Dprefix=/opt/perl \
    && make -j"$(nproc)" test_prep \
    && make install

# AddressSanitizer builds, configured as in perl5's CI ASAN job. One is threaded without -DDEBUGGING, to show what a
# bug does in a build without assertions; the other is unthreaded with -DDEBUGGING.
RUN mkdir -p /build/asan && cd /build/asan \
    && /src/Configure -des -Dmksymlinks -Dusedevel -Uversiononly -Dusethreads \
         -Dcc='clang -fsanitize=address' -Dld='clang -fsanitize=address' \
         -Doptimize='-O1 -g -fno-omit-frame-pointer' -Dprefix=/opt/perl-asan \
    && make -j"$(nproc)" test_prep \
    && make install
RUN mkdir -p /build/asan-debug && cd /build/asan-debug \
    && /src/Configure -des -Dmksymlinks -Dusedevel -Uversiononly -DDEBUGGING \
         -Dcc='clang -fsanitize=address -fno-omit-frame-pointer' -Dld='clang -fsanitize=address' \
         -Dprefix=/opt/perl-asan-debug \
    && make -j"$(nproc)" test_prep \
    && make install

# Run the test suite on the default build (everything except t/porting) and keep the output, so that failures that
# were there before a patch can be told from regressions. A failure here should not abort the image.
RUN cd /build/default \
    && (TEST_JOBS="$(nproc)" ./perl t/harness -nre='^porting/' > /opt/test-baseline.log 2>&1 \
        || echo "WARNING: t/harness reported failures, see /opt/test-baseline.log"); \
    tail -n 5 /opt/test-baseline.log
RUN for p in perl-asan perl-asan-debug; do \
      /opt/$p/bin/perl -le 'print "ok: $^X $]"' || echo "WARNING: /opt/$p/bin/perl did not run"; \
    done

# Record the supported releases from the checkout's tags: the latest release tag (v5.NN.M, no RCs) of each of the two
# newest stable series (NN even).
RUN (git -C /src tag -l 'v5.*' | grep -E '^v5\.[0-9]+\.[0-9]+$' \
       | awk -F. '$2 % 2 == 0' | sort -t. -k2,2n -k3,3n \
       | awk -F. '{last[$2]=$0} END {for (m in last) print last[m]}' \
       | sort -t. -k2,2n | tail -n 2 > /opt/supported-releases.txt; \
     test "$(wc -l < /opt/supported-releases.txt)" -eq 2) \
    || echo "WARNING: could not list the supported releases from the tags in /src"

# The perl under test first on PATH; Debian's perl stays at /usr/bin/perl.
ENV PATH=/opt/perl/bin:$PATH
