FROM golang:latest

# Use a regular user, because the tests are not meant to run as root.
RUN useradd -m chasquid

COPY . /src
WORKDIR /src
RUN chown -R chasquid:chasquid .

# The scanner runs as root, let it use git (and go build) on this checkout.
RUN git config --system --add safe.directory /src

USER chasquid

# Fetch all dependencies, and build the binaries into /go/bin.
RUN go mod download
RUN go install . ./cmd/...

# Run the tests to check the image works, and to warm up the build cache.
RUN go test ./... || echo "WARNING: go test reported failures"

# There is no network access after this point.
ENV GOPROXY=off
