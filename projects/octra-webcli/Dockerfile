FROM debian:bookworm

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates build-essential g++ gcc make pkg-config \
      libssl-dev libleveldb-dev git python3 \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# Build with portable CPU flags, debug info, and frame pointers so binaries built
# on the build VM run cleanly on the offline scanner VM and work with gdb/sanitizers.
RUN set -eu; \
    case "$(uname -m)" in \
      x86_64) ARCH_FLAGS="-march=x86-64-v2 -maes" ;; \
      aarch64|arm64) ARCH_FLAGS="-march=armv8-a+crypto" ;; \
      *) ARCH_FLAGS="" ;; \
    esac; \
    OCTRA_SKIP_AUTOSETUP=1 make -j"$(nproc)" \
      ARCH="$ARCH_FLAGS -g -fno-omit-frame-pointer"

# Offline smoke check: verify built binaries execute without network access.
RUN test -x /src/octra_wallet \
 && test -x /src/webcli \
 && test -f /src/pvac/build/libpvac.so \
 && /src/webcli --help >/dev/null
