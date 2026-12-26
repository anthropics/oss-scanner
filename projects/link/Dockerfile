# Scanner image for https://github.com/Christina-Assistant/Link (main branch).
# Link is a multi-language project: a Go/Gin API (server/), a Flutter/Dart client
# (frontend/) and a Rust image-processing crate (frontend/rust/link_core). While the
# network is available this build fetches every toolchain and dependency (Go modules,
# the Flutter SDK + pub cache, the Rust toolchain + crate cache), compiles all three,
# and runs their tests, so the audit can rebuild and rerun everything offline.

FROM golang:1.23-bookworm

ENV DEBIAN_FRONTEND=noninteractive \
    CI=true \
    FLUTTER_SUPPRESS_ANALYTICS=true \
    PUB_HOSTED_URL=https://pub.dev

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git curl unzip xz-utils zip libglu1-mesa file \
    && rm -rf /var/lib/apt/lists/*

# Flutter SDK, pinned to the version Link's CI uses (.github/workflows/ci.yml): 3.44.8.
# frontend/pubspec.lock requires Dart >= 3.12.2, which ships with this Flutter release.
ENV FLUTTER_ROOT=/opt/flutter
ENV PATH="${FLUTTER_ROOT}/bin:${FLUTTER_ROOT}/bin/cache/dart-sdk/bin:${PATH}"
RUN git clone --depth 1 --branch 3.44.8 https://github.com/flutter/flutter.git "${FLUTTER_ROOT}" \
    && flutter config --no-analytics --no-cli-animations \
    && flutter precache --linux \
    && flutter --version

# Rust toolchain for frontend/rust/link_core (flutter_rust_bridge cdylib + rlib).
ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo
ENV PATH="${CARGO_HOME}/bin:${PATH}"
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \
      | sh -s -- -y --profile minimal --default-toolchain stable --no-modify-path \
    && rustc --version && cargo --version

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# --- Flutter client (frontend/) ---
WORKDIR /src/frontend
# pubspec.lock was generated against the China pub mirror (pub.flutter-io.cn); point the
# in-image copy at pub.dev so it resolves from the scanner's build network.
RUN sed -i 's#https://pub.flutter-io.cn#https://pub.dev#g' pubspec.lock \
    && flutter pub get
# The deterministic suite Link's CI gates on: every test/*_test.dart except the
# long-running widget_test.dart. A failing test must not abort the image build.
RUN bash -c 'set -e; mapfile -d "" tests < <(find test -type f -name "*_test.dart" ! -name widget_test.dart -print0); flutter test --no-pub "${tests[@]}"' \
      > /tmp/flutter-test.log 2>&1 \
    || { echo "WARNING: flutter test reported failures; last lines:"; tail -n 30 /tmp/flutter-test.log; }

# --- Rust photo pipeline (frontend/rust/link_core) ---
# Decodes/rotates/re-encodes photos on the client before upload; covered by cargo test.
WORKDIR /src/frontend/rust/link_core
RUN cargo build --locked --all-targets \
    && { cargo test --locked > /tmp/rust-test.log 2>&1 \
         || { echo "WARNING: cargo test reported failures; last lines:"; tail -n 30 /tmp/rust-test.log; }; }

# --- Go/Gin backend (server/) ---
WORKDIR /src/server
RUN go mod download \
    && CGO_ENABLED=0 go build -o /tmp/city-link ./cmd/api \
    && CGO_ENABLED=0 go build -o /tmp/migrate ./cmd/migrate \
    && go vet ./...
# Handler integration tests use shared SQLite fixtures (mattn/go-sqlite3, built with CGO/gcc).
RUN { go test -timeout 10m ./... > /tmp/go-test.log 2>&1 \
      || { echo "WARNING: go test reported failures; last lines:"; tail -n 30 /tmp/go-test.log; }; }
