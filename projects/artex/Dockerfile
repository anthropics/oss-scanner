FROM golang:1.23-bookworm
ENV DEBIAN_FRONTEND=noninteractive

# Install Node.js 22 LTS (required to build the embedded Next.js UI)
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git \
    && curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Pre-fetch Go modules while network is still available
RUN go mod download

# Build the Next.js frontend (output goes to web/out)
RUN cd web && npm ci && npm run build:static

# Copy the built frontend into the Go embed path
RUN cp -r web/out server/webui/dist

# Build the main binary with the embedded UI and debug info
RUN CGO_ENABLED=0 go build -tags embedui \
      -gcflags="all=-N -l" \
      -o /usr/local/bin/artex ./cmd/artex
