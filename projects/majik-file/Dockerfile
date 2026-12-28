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
RUN test -f dist/cli/index.js && node dist/cli/index.js --version
RUN node --input-type=module -e "const api = await import('./dist/index.js'); const utils = await import('./dist/utils/index.js'); if (!api.MajikFile || !api.MJKBV4 || !utils.majikKeyToEncryptionIdentity) throw new Error('Missing package export')"
RUN npm pack --dry-run
