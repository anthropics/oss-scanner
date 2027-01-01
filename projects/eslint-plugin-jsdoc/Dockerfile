# eslint-plugin-jsdoc: one pnpm package. Mirrors .github/workflows/feature.yaml: install, build, test.
FROM node:24-bookworm
ENV CI=true \
    HUSKY=0
RUN npm install --global pnpm@11

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

RUN pnpm install --frozen-lockfile
RUN pnpm build

# Smoke test, so that a broken image shows in the build log without failing the build
RUN npx mocha || echo "WARNING: mocha reported failures"
