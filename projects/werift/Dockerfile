# Prepare a self-contained development and test environment for the scanner.
FROM golang:1.26-bookworm AS go-toolchain
FROM node:24-bookworm
COPY --from=go-toolchain /usr/local/go /usr/local/go
ENV DEBIAN_FRONTEND=noninteractive \
    CI=true \
    PATH=/usr/local/go/bin:$PATH \
    PLAYWRIGHT_BROWSERS_PATH=/opt/playwright \
    PLAYWRIGHT_SKIP_BROWSER_GC=1
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates git python3 python3-pip python3-venv build-essential \
    pkg-config cmake ninja-build perl openssl ffmpeg libavdevice-dev \
    libavfilter-dev libopus-dev libvpx-dev libsrtp2-dev libasound2-dev \
    libgstreamer1.0-0 gstreamer1.0-tools gstreamer1.0-plugins-base \
    gstreamer1.0-plugins-good gstreamer1.0-plugins-bad \
    gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-x \
    gstreamer1.0-alsa gstreamer1.0-pulseaudio \
    && rm -rf /var/lib/apt/lists/*
RUN npm install --global npm@11.16.0 --no-audit --no-fund
COPY . /src
WORKDIR /src

# Fetch the pinned WPT and mediasoup fixtures while the network is available.
RUN git config --global url."https://github.com/".insteadOf git@github.com: \
    && git submodule update --init --recursive --depth 1

# Build all first-party workspaces and prepare all browser harnesses.
RUN npm ci --no-audit --no-fund && npm run build
RUN npm ci --prefix e2e --no-audit --no-fund \
    && npm ci --prefix packages/ice-server/chrome-e2e --no-audit --no-fund \
    && npm ci --prefix packages/rtp/browser-e2e --no-audit --no-fund \
    && npm ci --prefix examples/turn-loopback/chrome-e2e --no-audit --no-fund \
    && npm install --prefix examples/e2e --no-audit --no-fund \
    && node examples/e2e/ensure-vendor.js
RUN cd e2e && npm exec -- playwright install --with-deps chromium firefox
RUN set -eu; for dir in . packages/ice-server/chrome-e2e packages/rtp/browser-e2e examples/turn-loopback/chrome-e2e examples/e2e; do \
      (cd "$dir" && npm exec -- playwright install chromium chromium-headless-shell); \
    done
RUN npm run build --prefix e2e

# BoringSSL: fetch only the pinned revision, then use the project's own builder.
RUN set -eu; \
    tool=packages/dtls/tools/boringssl-dtls13; \
    src=packages/dtls/third_party/boringssl; \
    pin="$(tr -d '[:space:]' < "$tool/BORINGSSL_REVISION")"; \
    mkdir -p "$src"; git -C "$src" init; \
    git -C "$src" remote add origin https://github.com/google/boringssl.git; \
    git -C "$src" fetch --depth 1 origin "$pin"; \
    git -C "$src" checkout --detach FETCH_HEAD; \
    cd packages/dtls/tests/e2e/boringssl; \
    bash ./fetch-and-build-boringssl.sh

# Build the Pion test peers in place; keep their Go dependencies available.
RUN set -eu; for tool in pion-ice-agent pion-sped; do \
      (cd "packages/ice/tools/$tool" && go mod download && CGO_ENABLED=0 go build -buildvcs=false -o "$tool" .); \
    done
# The SPED WebRTC fixture's upstream build.sh uses Docker. Reproduce its pinned
# build directly rather than require nested Docker inside the scanner.
RUN set -eu; \
    tool=/src/packages/webrtc/tools/pion-webrtc-sped; \
    pin="$(sed -n 's/^PION_WEBRTC_SPED_SHA=.*:-\([0-9a-f]*\)}"$/\1/p' "$tool/build.sh")"; \
    test -n "$pin"; \
    mkdir -p /opt/werift-fixtures/pion-webrtc /opt/werift-fixtures/pion-webrtc-sped; \
    git -C /opt/werift-fixtures/pion-webrtc init; \
    git -C /opt/werift-fixtures/pion-webrtc remote add origin https://github.com/fippo/pion-webrtc.git; \
    git -C /opt/werift-fixtures/pion-webrtc fetch --depth 1 origin "$pin"; \
    git -C /opt/werift-fixtures/pion-webrtc checkout --detach FETCH_HEAD; \
    cp "$tool/main.go" "$tool/go.mod" /opt/werift-fixtures/pion-webrtc-sped/; \
    cd /opt/werift-fixtures/pion-webrtc-sped; \
    go mod edit -replace github.com/pion/webrtc/v5=../pion-webrtc; \
    go mod tidy; CGO_ENABLED=0 go build -buildvcs=false -o "$tool/pion-webrtc-sped" .

# The published legacy release is an opt-in local interoperability fixture.
RUN npm install --prefix /opt/werift-legacy --ignore-scripts --no-audit --no-fund werift@0.26.0
# Install the pinned mediasoup fixture, including its native worker and browser.
RUN cd integration/werift-mediasoup-interop \
    && npm ci --no-audit --no-fund \
    && npm exec -- playwright install chromium chromium-headless-shell

# No test suite is privileged or run during image construction. The scanner can
# run any relevant tests offline using the commands in threat_model.md.
