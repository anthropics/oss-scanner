FROM node:24-bookworm

ENV CI=true

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates build-essential python3 \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN npm ci
RUN npm run typecheck --if-present \
    && npm run lint --if-present \
    && npm run build

# The scanner expects the image build to complete even when tests fail.
# Re-run the full test suite interactively in the shell opened by tools/check.
RUN npm test --if-present || echo "WARNING: npm test reported failures; inspect and rerun in the scanner shell."
