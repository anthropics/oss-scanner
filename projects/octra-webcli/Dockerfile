FROM debian:bookworm

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates \
      build-essential \
      g++ \
      clang \
      make \
      pkg-config \
      libssl-dev \
      libleveldb-dev \
      git \
      python3 \
      nodejs \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# Build the standard binaries (octra_wallet, webcli, pvac/build/libpvac.so) with
# portable ISA flags (avoiding build-host -march=native) and debug symbols.
RUN set -eux; \
    case "$(uname -m)" in \
      aarch64|arm64) ARCH_FLAGS="-march=armv8-a+crypto" ;; \
      x86_64|amd64)  ARCH_FLAGS="-march=x86-64 -maes -msse2" ;; \
      *)             ARCH_FLAGS="" ;; \
    esac; \
    OCTRA_SKIP_AUTOSETUP=1 make -j"$(nproc)" \
      ARCH="$ARCH_FLAGS -g -fno-omit-frame-pointer"; \
    ./webcli --help >/dev/null

# Also build an ASan+UBSan binary under /src/build_asan for offline memory-safety testing.
RUN set -eux; \
    case "$(uname -m)" in \
      aarch64|arm64) ARCH_FLAGS="-march=armv8-a+crypto" ;; \
      x86_64|amd64)  ARCH_FLAGS="-march=x86-64 -maes -msse2" ;; \
      *)             ARCH_FLAGS="" ;; \
    esac; \
    mkdir -p /src/build_asan /src/build_asan/pvac; \
    SAN_FLAGS="-fsanitize=address,undefined -fno-omit-frame-pointer -g -O1"; \
    g++ -std=c++17 $SAN_FLAGS $ARCH_FLAGS -Wall -pthread -fPIC -shared \
      -I/src/pvac/include -o /src/build_asan/pvac/libpvac.so /src/pvac/pvac_c_api.cpp; \
    gcc $SAN_FLAGS $ARCH_FLAGS -Wall -c -o /src/build_asan/tweetnacl.o /src/lib/tweetnacl.c; \
    gcc $SAN_FLAGS $ARCH_FLAGS -Wall -c -o /src/build_asan/randombytes.o /src/lib/randombytes.c; \
    g++ -std=c++17 $SAN_FLAGS $ARCH_FLAGS -Wall -pthread -DCPPHTTPLIB_OPENSSL_SUPPORT -I/src/pvac \
      -o /src/build_asan/octra_wallet /src/main.cpp \
      /src/lib/program_cli_app.cpp /src/lib/program_cli_adapters.cpp /src/lib/program_cli_runtime.cpp \
      /src/lib/program_rpc_value.cpp /src/lib/program_rpc.cpp /src/lib/program_cli_plan.cpp \
      /src/lib/program_source_plan.cpp /src/lib/program_package_plan.cpp /src/lib/program_web_package.cpp \
      /src/lib/program_terminal.cpp /src/lib/program_wallet.cpp /src/lib/limited_file.cpp \
      /src/build_asan/tweetnacl.o /src/build_asan/randombytes.o \
      -lssl -lcrypto -lleveldb -L/src/build_asan/pvac -lpvac \
      -Wl,-rpath,'$ORIGIN/pvac'; \
    ASAN_OPTIONS=detect_leaks=0 /src/build_asan/octra_wallet --help >/dev/null
