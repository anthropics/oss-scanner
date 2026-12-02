# Swell Protocol (https://github.com/swellchat/swell-protocol): an end-to-end encryption library for
# private messaging (hybrid X25519 + ML-KEM-768 handshake, double ratchet plus a post-quantum ratchet).
#
# The repository holds a Kotlin/JVM library (android/swellprotocol, Bouncy Castle) and a Swift package
# (ios/SwellProtocol). The Swift package uses Apple CryptoKit and does not build on Linux, so this image
# builds the Kotlin library, its tests and the Jazzer fuzz targets; the Swift sources stay in /src for
# reading. Both implementations reproduce the same vectors in docs/protocol-vectors/.
FROM eclipse-temurin:17-jdk-noble
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src/android

# Download Gradle and every dependency, compile the library, its tests and the fuzz targets, while
# there is a network. Later runs can use --offline.
RUN ./gradlew --no-daemon --console=plain :swellprotocol:assemble :swellprotocol:testClasses :fuzz:fuzzJars

# Run the unit tests (protocol vectors, handshake, ratchet, codecs). A failing test does not abort the build.
RUN ./gradlew --no-daemon --console=plain --continue :swellprotocol:test \
    || echo "WARNING: the unit tests reported failures"
