# Tiptap (https://github.com/ueberdosis/tiptap), a pnpm workspace built with Vite+ (`vp`).
# Installs every dependency from the committed pnpm-lock.yaml, builds all packages under packages/ and the demo
# site, and runs the unit tests, so that everything is in the image before the network is removed.
FROM node:24-bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    CI=true \
    VP_GIT_HOOKS=0 \
    DO_NOT_TRACK=1
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates git \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# pnpm at the version `packageManager` pins in package.json
RUN npm install --global "$(node -p "require('./package.json').packageManager")"

# All workspace dependencies, including vite-plus (the `vp` CLI), vitest and Playwright
RUN pnpm install --frozen-lockfile

# Build every package (dist/ in each of packages/*), as CI's "Build packages" job does
RUN pnpm exec vp run build

# Static demo site in demos/dist, useful for exercising the editor in a browser
RUN pnpm exec vp run build:demos

# Headless Chromium for the Playwright e2e tests under demos/ (`pnpm exec playwright test --project=chromium`).
# Not fatal: the unit tests and the built packages do not need it.
RUN pnpm exec playwright install --with-deps --only-shell chromium \
    || echo "WARNING: Playwright Chromium was not installed; e2e tests will not run"

# Unit tests (vitest). A failing test must not abort the build.
RUN pnpm exec vp test || echo "WARNING: unit tests reported failures"
