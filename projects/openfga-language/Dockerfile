# Scanner image for https://github.com/openfga/language (main).
#
# The repository holds one ANTLR grammar and three libraries built on it. This enrolment covers the Go library
# (pkg/go), which the OpenFGA server and CLI depend on; the JavaScript and Java libraries are not built here. The
# audit runs offline, so this build fetches every Go module, compiles the library and its tests (with and without
# -race), and installs the ANTLR tool so the Go parser can be regenerated from the grammar. threat_model.md, next to
# this file, says how to use each of them.

# pkg/go/go.mod sets `go 1.26.0` and CI tests on 1.26 and 1.27.
FROM golang:1.27-trixie

ENV DEBIAN_FRONTEND=noninteractive \
    CGO_ENABLED=1

# jq to read and edit JSON models; a Java runtime for the ANTLR tool only.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git jq default-jre-headless \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The ANTLR tool, at the version antlr.Containerfile pins, as `antlr4`. The generated parser is checked in, so the
# build below does not need it. It is here because the Makefile's `antlr-gen` targets run it through Docker, which
# does not exist in this image, and a change to the grammar needs the parser regenerated.
#
# Two things make its output match the checked-in parser byte for byte, as CI's check-gen job requires. The Makefile
# mounts the checkout at /app and names the grammars by that path, which ANTLR writes into each file's first line, so
# /app links to /src. And ANTLR runs gofmt on its Go output when gofmt is on PATH, which it is not in the Makefile's
# container, so the wrapper runs ANTLR with a PATH that has Java and nothing from Go.
RUN ANTLR_VERSION="$(sed -n 's/^ARG ANTLR_VERSION=//p' antlr.Containerfile)" \
    && mkdir -p /opt/antlr \
    && curl -fsSL -o /opt/antlr/antlr-complete.jar \
         "https://www.antlr.org/download/antlr-${ANTLR_VERSION:-4.13.1}-complete.jar" \
    && printf '#!/bin/sh\nPATH=/usr/bin:/bin exec java -jar /opt/antlr/antlr-complete.jar "$@"\n' \
         > /usr/local/bin/antlr4 \
    && chmod 0755 /usr/local/bin/antlr4 \
    && ln -s /src /app

# From here on use the Go toolchain in the image, never a downloaded one.
ENV GOTOOLCHAIN=local

# Every package, and its tests compiled with and without the race detector so the build cache is warm offline. A step
# that fails fails the build, and primary_contact gets the log.
RUN cd pkg/go \
    && go mod download \
    && go build ./... \
    && go test -run '^$' ./... \
    && go test -race -run '^$' ./...

# The tests, so the log shows the image works without letting a failure abort the build.
RUN (cd pkg/go && timeout 900 go test -count=1 -race ./... \
       || echo "WARNING: go test reported failures")

# Everything is fetched. From here on the go command must not try to reach a proxy.
ENV GOPROXY=off \
    GOSUMDB=off

CMD ["bash"]
