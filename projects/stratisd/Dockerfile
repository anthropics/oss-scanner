# Dockerfile for stratisd - a storage management daemon written in Rust
FROM fedora:latest

# Install Rust toolchain and build dependencies
RUN dnf install -y \
      make \
      gcc \
      pkg-config \
      git \
      rust \
      cargo \
      dbus-devel \
      libblkid-devel \
      systemd-devel \
      cryptsetup-devel \
      device-mapper-devel \
      glibc-static \
      clang \
      clang-devel \
    && dnf clean all

# Scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Build the project with debug profile for better analysis
RUN PROFILEDIR=debug make build-all-rust

# Run tests (don't fail the build if tests fail, just warn)
RUN make test || echo "WARNING: make test reported failures"
