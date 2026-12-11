# Signal-Server (https://github.com/signalapp/Signal-Server), the server behind Signal's accounts, messages, keys,
# attachments and the other services the apps talk to.
#
# Built the way CI's Service CI job builds it, with the JDK that the Signal-Server repository's .java-version file names
# (Temurin 27) and the version of Maven that its Maven wrapper pins. The spam filter is a private submodule that the
# scanner's clone leaves out; the build then switches on its exclude-spam-filter profile by itself. CI's tests also run
# against FoundationDB, DynamoDB, Redis and LocalStack, which the tests start in containers through Testcontainers. The
# scan has no Docker, so the test classes that use them error during the scan; the rest run offline.
FROM eclipse-temurin:27-jdk-resolute
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8
# The Maven wrapper needs unzip: without it, it downloads the .tar.gz distribution, which fails the .zip checksum.
RUN apt-get update && apt-get install -y --no-install-recommends unzip \
    && rm -rf /var/lib/apt/lists/*

# Scanner contract: the scanner builds this Dockerfile with the Signal-Server checkout as the build context, and the
# checkout must live inside the image, at /src.
COPY . /src
WORKDIR /src

# Compile every module and its tests, and install them in the local repository, so that a single module builds and
# tests offline later.
RUN ./mvnw -B -e install -DskipTests

# Surefire downloads its JUnit provider the first time tests run, which the offline scan could not do. The tests in
# websocket-resources are few, fast and need no services, so running them fetches the provider that every module uses.
RUN ./mvnw -B -e -pl websocket-resources test

# The scan has no network. Make every later Maven run offline, so that a forgotten -o cannot stall on a repository.
ENV MAVEN_ARGS=-o
