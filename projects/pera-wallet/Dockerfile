# Pera Wallet is a pnpm + Turbo React Native monorepo. This image prepares the TypeScript side only: dependencies,
# the package builds and the unit tests. No Android or iOS native build is done.
FROM node:22-bookworm

ENV CI=true \
    NODE_OPTIONS=--max-old-space-size=8192 \
    TURBO_TELEMETRY_DISABLED=1

RUN corepack enable

COPY . /src
WORKDIR /src

# Some packages fetch prebuilt binaries during install, so retry once on a network hiccup.
RUN git config --global --add safe.directory /src \
    && (pnpm install --frozen-lockfile || pnpm install --frozen-lockfile)

RUN pnpm build

# Unit tests are offline (network is mocked with MSW). A failing test does not fail the build.
RUN printf '#!/usr/bin/env bash\ncd /src\nexec pnpm test:unit "$@"\n' > /usr/local/bin/pera-oss-test \
    && chmod +x /usr/local/bin/pera-oss-test
RUN pera-oss-test --concurrency=2 || echo "WARNING: unit tests reported failures"

CMD ["bash"]
