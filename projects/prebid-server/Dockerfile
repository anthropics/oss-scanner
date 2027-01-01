FROM golang:1.26-bookworm

COPY . /src
WORKDIR /src
# Some adapters use native libraries. Keep the module cache for offline tests.
ENV CGO_ENABLED=1
RUN go mod download && go build -o /usr/local/bin/prebid-server .
