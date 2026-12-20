# Match 2S-UI's Linux CI profile. Keep both toolchains for offline tests.
FROM node:25-trixie-slim AS node
FROM golang:1.27-trixie
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules/ /usr/local/lib/node_modules/
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
 && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

WORKDIR /src
COPY . /src
# One npm install builds both the operator panel and subscriber dashboard.
RUN cd frontend && npm ci --no-audit --no-fund && npm run build \
 && mkdir -p ../web/html ../sub/dashboard \
 && cp -R dist/. ../web/html/ && cp -R subscriber/dist/. ../sub/dashboard/

# Same tags and linker setting as .github/workflows/ci.yml (no Cronet).
ENV CGO_ENABLED=1 \
    BUILD_TAGS=with_quic,with_grpc,with_utls,with_acme,with_gvisor,http2legacy,badlinkname,tfogo_checklinkname0,with_tailscale,with_cloudflared,with_openconnect,with_openvpn,with_usbip
RUN go build -buildvcs=false -tags "$BUILD_TAGS" -ldflags="-checklinkname=0" -o /src/sui . \
 && go test -buildvcs=false -tags "$BUILD_TAGS" -ldflags="-checklinkname=0" ./...

# The upstream CI runs tools/check with --no-shell. Exercise the built
# environment with only loopback available, including uncached Go tests.
RUN --network=none test -x /src/sui && test -s web/html/index.html && test -s sub/dashboard/index.html \
 && go test -count=1 -buildvcs=false -tags "$BUILD_TAGS" -ldflags="-checklinkname=0" ./... \
 && cd frontend && npm run build
