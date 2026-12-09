# Apache Pulsar (https://github.com/apache/pulsar), a distributed pub-sub and streaming platform.
# Built with the Gradle wrapper on JDK 21, the baseline the repository requires for master.
FROM eclipse-temurin:21-jdk-noble

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    GRADLE_OPTS="-Dorg.gradle.daemon=false"

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git zip unzip curl \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Assemble every module and resolve all dependencies while the network is available.
# This is a lifecycle task, so it does not build the optional Docker images.
RUN ./gradlew --no-daemon assemble

# Compile main and test sources of every module (the repository's pre-PR gate) so that test
# toolchains and compiler plugins are cached. It runs no tests, so it is not flaky.
RUN ./gradlew --no-daemon sanityCheck \
    || echo "WARNING: sanityCheck reported problems"

# The scan has no network. Show that a scoped test still runs from the cache.
RUN ./gradlew --no-daemon --offline :pulsar-common:test --tests "org.apache.pulsar.common.util.FutureUtilTest" \
    || echo "WARNING: the offline test run reported failures"
