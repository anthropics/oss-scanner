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
    && npm test --if-present \
    && npm run build
RUN npm run test:package
