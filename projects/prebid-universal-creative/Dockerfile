FROM node:20-bookworm

# Use system Chromium so the Karma tests can run offline.
RUN apt-get update && apt-get install -y --no-install-recommends chromium \
    && rm -rf /var/lib/apt/lists/*
ENV PUPPETEER_SKIP_DOWNLOAD=true \
    PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1 \
    CHROME_BIN=/usr/bin/chromium

COPY . /src
WORKDIR /src
RUN npm ci --no-audit --no-fund && npx gulp build
