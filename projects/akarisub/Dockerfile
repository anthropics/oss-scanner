# Builds AkariSub (libass and its dependencies compiled to WASM with Emscripten, plus the TypeScript wrapper)
# and runs its tests. Network access is available only during this build; everything is fetched here.
FROM debian:bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git unzip xz-utils build-essential clang cmake make pkg-config python3 \
      autoconf automake autopoint bison flex gettext gperf libtool \
    && rm -rf /var/lib/apt/lists/*

# Emscripten and Bun at the versions CI and mise.toml pin.
ENV EMSDK=/opt/emsdk
RUN git clone --depth 1 https://github.com/emscripten-core/emsdk.git $EMSDK \
    && $EMSDK/emsdk install 6.0.6 && $EMSDK/emsdk activate 6.0.6
RUN curl -fsSL https://bun.sh/install | bash -s "bun-v1.4.2"
ENV PATH=/root/.bun/bin:$PATH

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The native libraries (libass, FreeType, HarfBuzz, fontconfig, FriBidi, expat, Brotli) are git submodules.
RUN git submodule sync --recursive && git submodule update --init --recursive \
    && bun install --frozen-lockfile

# Build the WASM and TypeScript as the maintainers ship it.
RUN . $EMSDK/emsdk_env.sh && bun run build

# Make the Emscripten toolchain available in every shell, for rebuilding after a patch.
RUN echo '. /opt/emsdk/emsdk_env.sh >/dev/null 2>&1' >> /root/.bashrc

# Cheap tests, so the image is known to work. Failures do not fail the build.
RUN (bun run typecheck || echo "WARNING: typecheck reported errors") \
    && (bun test ./tests || echo "WARNING: bun test reported failures")
