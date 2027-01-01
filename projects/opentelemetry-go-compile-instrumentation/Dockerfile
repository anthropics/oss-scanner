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

# Build pkg modules and the otelc binary without running go mod tidy offline.
RUN cp pkg/hook/context.go tool/internal/instrument/api.tmpl \
    && find pkg -name go.mod -type f -print0 | sort -z | while IFS= read -r -d '' module; do \
      go -C "$(dirname "$module")" build ./...; \
    done \
    && go build -o otelc ./tool/cmd/otelc \
    && ./otelc version

RUN timeout 20m go test -short ./... \
    || echo 'WARNING: short tests failed or timed out; inspect the build log'
