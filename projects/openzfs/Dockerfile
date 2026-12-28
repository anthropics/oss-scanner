# OpenZFS: builds the userland tools and libraries (with ztest, zdb and the
# unit tests) plus the Linux kernel modules against the distribution kernel
# headers. OpenZFS is cross-platform: the FreeBSD code under module/os/freebsd
# and lib/libspl/os/freebsd is in the checkout and in scope, but is not compiled
# here (it needs a FreeBSD kernel tree). Network access is removed after this build.
FROM debian:bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git gdb file \
      autoconf automake build-essential libtool pkg-config \
      libblkid-dev libssl-dev libtirpc-dev libunwind-dev uuid-dev zlib1g-dev \
      libudev-dev libaio-dev libattr1-dev libelf-dev libffi-dev libpam0g-dev \
      libcurl4-openssl-dev python3 python3-dev python3-setuptools python3-cffi \
      linux-headers-$(dpkg --print-architecture) \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Debug build (assertions on, debug info, frame pointers) of userland and kernel modules.
RUN KOBJ="$(ls -d /usr/src/linux-headers-*-$(dpkg --print-architecture) | head -n1)" \
    && ./autogen.sh \
    && ./configure --with-config=all --with-linux="$(ls -d /usr/src/linux-headers-*-common | head -n1)" \
         --with-linux-obj="$KOBJ" --enable-debug --enable-debuginfo \
         CFLAGS="-g -O1 -fno-omit-frame-pointer" \
    && make -j"$(nproc)"

# Build and run the userland unit tests; failures do not abort the image.
RUN make -j"$(nproc)" unit || echo "WARNING: unit tests reported failures"
