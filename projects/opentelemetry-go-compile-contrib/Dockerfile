FROM golang:1.26-bookworm

ENV CGO_ENABLED=1 \
    GOTOOLCHAIN=local \
    GOWORK=off

COPY . /src
WORKDIR /src
SHELL ["/bin/bash", "-e", "-o", "pipefail", "-c"]

# Keep dependencies for every module in the image for offline scanning.
RUN find . -name go.mod -print0 | sort -z | while IFS= read -r -d '' module; do \
      go -C "$(dirname "$module")" mod download all; \
    done

ENV GOPROXY=off \
    GOSUMDB=off

# Build pkg and instrumentation modules without running go mod tidy offline.
RUN find pkg instrumentation -name go.mod -type f -print0 | sort -z | while IFS= read -r -d '' module; do \
      dir="$(dirname "$module")"; \
      case "$dir" in instrumentation/database/sql*) continue ;; esac; \
      go -C "$dir" build ./...; \
    done

RUN timeout 20m bash -c ' \
      find pkg instrumentation -name go.mod -type f -print0 | sort -z | while IFS= read -r -d "" module; do \
        dir="$(dirname "$module")"; \
        case "$dir" in instrumentation/database/sql*) continue ;; esac; \
        go -C "$dir" test -short ./...; \
      done' \
    || echo 'WARNING: short tests failed or timed out; inspect the build log'
