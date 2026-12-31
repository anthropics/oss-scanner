# Hiddify app: the Flutter client (lib/) and its Go core (the hiddify-core submodule, with
# hiddify-sing-box and ray2sing nested in it). Everything the audit needs is fetched here:
# the Flutter and Go toolchains, the submodules, every pub package and Go module.
FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git unzip xz-utils zip build-essential clang lld cmake ninja-build pkg-config \
      libgtk-3-dev liblzma-dev libstdc++-12-dev libayatana-appindicator3-dev python3 make file \
    && rm -rf /var/lib/apt/lists/*

# Versions as CI pins them: Flutter in .github/actions/setup-flutter, Go in hiddify-core/go.mod.
ARG FLUTTER_VERSION=3.50.3
RUN git clone --depth 1 --branch "$FLUTTER_VERSION" https://github.com/flutter/flutter.git /opt/flutter
ENV PATH=/opt/flutter/bin:/root/.pub-cache/bin:/usr/local/go/bin:/root/go/bin:$PATH \
    FLUTTER_SUPPRESS_ANALYTICS=true \
    GOTOOLCHAIN=local \
    GOFLAGS="-mod=mod -ldflags=-checklinkname=0"
RUN git config --global --add safe.directory '*' \
    && flutter config --no-analytics --no-cli-animations --enable-linux-desktop \
    && flutter precache --linux --no-android --no-ios --no-web

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The submodule URL is ssh; fetch it anonymously over https.
RUN git config --global url."https://github.com/".insteadOf "ssh://git@github.com/" \
    && git config --global --add url."https://github.com/".insteadOf "git@github.com:" \
    && git submodule update --init --recursive --depth 50

RUN GO_VERSION=$(awk '/^go /{print $2; exit}' hiddify-core/go.mod) \
    && curl -fsSL "https://go.dev/dl/go${GO_VERSION}.linux-amd64.tar.gz" | tar -C /usr/local -xz \
    && go version

# Core: every module (test dependencies included), then the CLI with the release tags. NAIVE=0
# leaves out cronet, a prebuilt native library. GOFLAGS carries -checklinkname=0 for every go
# command, as the Makefile's LDFLAGS do: sing-box links into runtime internals with go:linkname.
RUN cd hiddify-core \
    && go mod download all \
    && (cd ray2sing && go mod download all) \
    && TAGS="$(make -s NAIVE=0 print-CLI_TAGS)" \
    && echo "tags: $TAGS" \
    && go build -trimpath -tags "$TAGS" -o bin/HiddifyCli ./cmd/main

# App: packages and generated code (translations, freezed, riverpod, drift), as `make common-prepare` does.
RUN flutter pub get \
    && dart run slang \
    && dart run build_runner build --delete-conflicting-outputs

# Cheap checks that the image works; failures do not abort the build.
RUN (cd hiddify-core && timeout 900 go test -count=1 -tags "$(make -s NAIVE=0 print-CLI_TAGS)" ./v2/... ./cmd/... \
      || echo "WARNING: go test reported failures")
RUN (timeout 900 flutter test --no-pub || echo "WARNING: flutter test reported failures")
