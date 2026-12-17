# Byte Buddy (https://github.com/raphw/byte-buddy), a code generation and manipulation library for the JVM.
# Built with the Maven wrapper on JDK 21; the java21-compatibility profile activates itself on this JDK.
FROM eclipse-temurin:21-jdk-noble
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Compile every module, including the Jazzer fuzzing harnesses (-Pfuzz), and install into the image's local
# repository so that later offline builds of a single module can resolve its sibling modules. This also runs the
# Gradle build of byte-buddy-gradle-plugin once, so that Gradle and its dependencies are cached.
RUN ./mvnw --batch-mode --no-transfer-progress -Pfuzz -DskipTests install

# Run the unit tests while there is a network, so that Surefire and its providers are cached.
# A failing test does not abort the build.
RUN ./mvnw --batch-mode --no-transfer-progress -Pfuzz verify \
    || echo "WARNING: the unit tests reported failures"

# The scan has no network. Make every later Maven run offline.
RUN echo "-o" >> /src/.mvn/maven.config

# Show that a test runs with what the image holds.
RUN ./mvnw --batch-mode --no-transfer-progress -pl byte-buddy-dep test -Dtest='ByteBuddyTest' \
    || echo "WARNING: the offline test run reported failures"
