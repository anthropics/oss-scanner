FROM debian:bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
        bison \
        build-essential \
        ca-certificates \
        flex \
        git \
        libcap-ng-dev \
        liburiparser-dev \
        libyajl-dev \
        pkg-config \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# Build and install the libraries in dependency order.
RUN set -eu; \
    build_library() { \
        component="$1"; \
        library="/opt/${component##*/}"; \
        printf 'Building %s from main\n' "$component"; \
        git clone --branch main --depth 1 "https://gitlab.com/prpl-foundation/components/${component}.git" "$library"; \
        git -C "$library" rev-parse HEAD; \
        make -C "$library" -j"$(nproc)"; \
        make -C "$library" install; \
        ldconfig; \
    }; \
    # Core Ambiorix data structures and variants.
    build_library ambiorix/libraries/libamxc; \
    # Ambiorix signal and slot handling.
    build_library ambiorix/libraries/libamxp; \
    # Ambiorix data model and transactions.
    build_library ambiorix/libraries/libamxd; \
    # Ambiorix module loading and dispatch.
    build_library ambiorix/libraries/libamxm; \
    # JSON serialization for Ambiorix variants.
    build_library ambiorix/libraries/libamxj; \
    # Trace logging for the module and DHCP library.
    build_library core/libraries/libsahtrace; \
    # Parsing and encoding of DHCP options.
    build_library core/libraries/libdhcpoptions

RUN git rev-parse HEAD && make -j"$(nproc)" && make install && ldconfig
