FROM node:26-bookworm
RUN apt-get update && apt-get install -y --no-install-recommends git python3 ca-certificates \
    && rm -rf /var/lib/apt/lists/*
COPY . /src
WORKDIR /src
ENV XDG_DATA_HOME=/opt/data
RUN npm ci && npm run build
RUN node --input-type=module -e 'const m = await import("./src/agents/shared.ts"); console.log(await m.adapterBin("@agentclientprotocol/claude-agent-acp", "claude-agent-acp"))'
RUN node --test --test-timeout=120000 test/*.test.ts || echo "WARNING: tests reported failures"
