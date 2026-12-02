# loopback-server, built and tested as its CI (.github/workflows/ci.yml) does: pnpm install --frozen-lockfile, then the
# checks and the tests. Node is the release CI uses, and pnpm is the one package.json names.
FROM node:24.23.0-bookworm
ENV DEBIAN_FRONTEND=noninteractive CI=true
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates git \
    && rm -rf /var/lib/apt/lists/*
RUN npm install --global pnpm@11.18.0

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

RUN pnpm install --frozen-lockfile
RUN pnpm generate && pnpm typecheck && pnpm build

# The tests run again offline. A failing test must not abort the image build.
RUN pnpm test || echo "WARNING: pnpm test reported failures"
