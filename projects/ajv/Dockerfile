FROM node:24-bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    CI=true
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates git \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

RUN npm install --no-audit --no-fund
RUN git submodule update --init
RUN npm run build
RUN npm run json-tests && npm link && npm link --legacy-peer-deps ajv
RUN AJV_FULL_TEST=true timeout 1200 npm run test-spec || echo "WARNING: npm run test-spec reported failures"
