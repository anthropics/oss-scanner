# Prepared against TanStack/db 42edc359116db2e369ab499e1407d845a474007f.
# Build context is the upstream repository, NOT the enrollment repository.
FROM node:22.23.5-bookworm@sha256:452a97b71465cc1dfb61eddf8e5f3b6f156bab7de21f37d25d8a61eaccc24844
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates git python3 make g++ pkg-config sqlite3 \
    && rm -rf /var/lib/apt/lists/*
RUN npm install --global pnpm@11.29.0
ENV CI=true NX_DAEMON=false NX_NO_CLOUD=true HUSKY=0
COPY . /src
WORKDIR /src
# Fail if main changes its toolchain; review the Dockerfile instead of silently drifting.
RUN test "$(node -p 'require("./package.json").packageManager.split("+")[0]')" = "pnpm@11.29.0" \
    && test "$(cat .nvmrc)" = "22.23.5"
# Preserve upstream lifecycle-script allowlists and supply-chain policies.
RUN pnpm install --frozen-lockfile
# Explicit projects avoid affected-mode no-op builds on a fresh checkout.
RUN pnpm --filter @tanstack/node-db-sqlite-persistence... --filter @tanstack/cloudflare-durable-objects-db-sqlite-persistence... run build
# CI=true keeps Vitest noninteractive. Failure must fail the image build.
RUN pnpm --filter @tanstack/db-sqlite-persistence-core --filter @tanstack/node-db-sqlite-persistence --filter @tanstack/cloudflare-durable-objects-db-sqlite-persistence run test
CMD ["bash"]
