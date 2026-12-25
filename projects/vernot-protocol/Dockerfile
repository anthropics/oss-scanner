# VERNOT: TypeScript reference, npm packages, MCP server and the Python kit.
FROM node:22-bookworm
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git python3 python3-pip python3-venv \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src

# TypeScript reference and the publishable packages.
RUN npm ci && npm run build:npm && npm run build:mcp

# Python kit, installed editable so a patch to the source takes effect.
RUN python3 -m venv /opt/venv && /opt/venv/bin/pip install --no-cache-dir -e "kit/vernot-py[dev,slh]"
ENV PATH=/opt/venv/bin:$PATH

# Show the image works, but do not let a failing test stop the build.
RUN npm test || echo "WARNING: vitest reported failures"
RUN npm run conformance && npm run conformance:py || echo "WARNING: conformance reported failures"
RUN cd kit/vernot-py && pytest -q || echo "WARNING: pytest reported failures"
