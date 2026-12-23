ARG RUST_VERSION=1.98
FROM rust:${RUST_VERSION}-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    PNPM_HOME="/pnpm"
ENV PATH="$PNPM_HOME:$PATH"

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git xz-utils \
      bubblewrap \
      texlive-latex-base texlive-latex-recommended \
    && curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && corepack enable \
    && rm -rf /var/lib/apt/lists/*

# Typst (not in bookworm apt; official release is a single static binary)
RUN curl -fsSL https://github.com/typst/typst/releases/latest/download/typst-x86_64-unknown-linux-musl.tar.xz \
    | tar -xJ --strip-components=1 -C /usr/local/bin --wildcards '*/typst'

# Scanner contract: checkout lives at /src
COPY . /src
WORKDIR /src

# Cheap non-blocking tests
RUN cargo build --locked --bin server && \
    cargo test --locked --no-run && \
    (cargo test --locked || echo "WARNING: cargo test reported failures")

#ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright
RUN cargo build --locked --bin test_server && \
    cd /src/frontend && \
    pnpm install --frozen-lockfile && \
    #pnpm exec playwright install --with-deps chromium && \
    pnpm build
    #(CI=true pnpm test || echo "WARNING: frontend tests reported failures")
