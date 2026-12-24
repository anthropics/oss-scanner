# Resume Matcher built from source with the versions its own Dockerfile pins: Python 3.14 for the FastAPI backend,
# Node.js 26.15.1 for the Next.js frontend, and Debian's Chromium for the PDF renderer. Everything the tests and a
# local run need is fetched here, because the scan runs with no network.
FROM node:26.15.1-bookworm AS node

FROM python:3.14-bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    NEXT_TELEMETRY_DISABLED=1

# Node.js and npm at the version in the repository's .nvmrc.
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx \
    && node --version && npm --version

# Chromium renders the frontend's /print pages to PDF (apps/backend/app/pdf.py); the CJK fonts are the ones the
# release image ships.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git chromium fonts-noto-cjk \
    && rm -rf /var/lib/apt/lists/* \
    && chromium --version

# scanner contract: the checkout lives inside the image, at /src
COPY . /src

# Backend: the hash-locked runtime dependencies the release image installs, then the app itself (editable) with
# the test tools pinned in pyproject.toml.
WORKDIR /src/apps/backend
RUN pip install --require-hashes --no-deps -r requirements-lock.txt \
    && pip install -e ".[dev]" \
    && pip check

# Frontend: the locked dependencies and a production build, so `npm run start` serves the app offline.
WORKDIR /src/apps/frontend
RUN npm ci && npm run build

# Run the cheap tests so you know the image works, but do not let a failing test abort the build.
RUN cd /src/apps/backend \
    && (python -m pytest -q -p no:cacheprovider -n auto --maxprocesses=4 tests/unit \
        || echo "WARNING: the backend unit tests reported failures")
RUN cd /src/apps/frontend \
    && (npm run test || echo "WARNING: the frontend tests reported failures")

WORKDIR /src
