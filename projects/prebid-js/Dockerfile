FROM node:24-bookworm

# Use system Chromium so browser tests can run offline.
RUN apt-get update && apt-get install -y --no-install-recommends chromium \
    && rm -rf /var/lib/apt/lists/*
ENV PUPPETEER_SKIP_DOWNLOAD=true \
    PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium \
    CHROME_BIN=/usr/bin/chromium

COPY . /src
WORKDIR /src
RUN npm ci --no-audit --no-fund && npm run build
ENV VITEST_EXECUTABLE_PATH=/usr/bin/chromium
