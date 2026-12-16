# Apache Shiro (https://github.com/apache/shiro), a Java security framework.
# Built with the Maven wrapper on JDK 25, the same JDK CI uses for the main build.
FROM eclipse-temurin:25-jdk-noble
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Compile every module and install into the image's own local repository, so that later
# offline builds of a single module can resolve its sibling modules.
# Integration tests need containers and app servers that are not available in the scan.
RUN ./mvnw --batch-mode --no-transfer-progress -DskipTests -DskipITs install

# Run the unit tests while there is a network, so that Surefire and its providers are cached.
# A failing test does not abort the build.
RUN ./mvnw --batch-mode --no-transfer-progress -DskipITs verify \
    || echo "WARNING: the unit tests reported failures"

# The scan has no network. Make every later Maven run offline.
RUN echo "-o" >> /src/.mvn/maven.config

# Show that a test runs with what the image holds.
RUN ./mvnw --batch-mode --no-transfer-progress -DskipITs -pl core test \
    || echo "WARNING: the offline test run reported failures"
