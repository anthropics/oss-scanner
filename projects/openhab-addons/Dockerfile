FROM eclipse-temurin:21-jdk-resolute
ENV DEBIAN_FRONTEND=noninteractive \
    MAVEN_OPTS="-Xmx2g -Dmaven.wagon.http.retryHandler.count=5 -Dmaven.wagon.httpconnectionManager.ttlSeconds=25 -Dorg.slf4j.simpleLogger.log.org.apache.maven.cli.transfer.Slf4jMavenTransferListener=warn"
RUN apt-get update && apt-get install -y --no-install-recommends git ca-certificates bc unzip curl \
    && rm -rf /var/lib/apt/lists/*

# Scanner contract: the checkout lives inside the image at /src.
COPY . /src
WORKDIR /src

# Build and install all modules with the script used in openHAB Add-ons' CI. The CI build takes more than an hour, so
# static analysis, linting and feature verification are skipped. Tests are compiled, but not run here.
RUN MAVEN_OPTS="$MAVEN_OPTS -Xmx6g" ./.github/scripts/maven-build install -B -T 1.25C -U \
    -DskipChecks -DskipTests -Dspotless.check.skip=true -Dmarkdownlint.skip=true -Dfeatures.verify.skip=true

# Run the tests of a few add-ons and the formatter once, so that the JUnit providers (JUnit 5, and JUnit 4 for
# lametrictime) and Spotless are available offline.
# Maven records which repository each file came from and rejects some cached files offline because of that. Deleting
# these records makes the whole local repository usable without network access.
RUN ./mvnw -B -ntp test -DskipChecks -Dspotless.check.skip=true -Dmarkdownlint.skip=true \
      -pl :org.openhab.binding.ipcamera,:org.openhab.binding.lametrictime,:org.openhab.binding.sonos,:org.openhab.io.mcp \
    && ./mvnw -B -ntp spotless:check -pl :org.openhab.binding.sonos \
    && find /root/.m2/repository -name _remote.repositories -delete

# Defaults for every later Maven call, which runs without network access. The last two options skip downloads that are
# already in the image: XML schemas, and the helper libraries of the JavaScript and Python scripting add-ons.
ENV MAVEN_ARGS="-o -B -ntp -DskipChecks -Dspotless.check.skip=true -Dmarkdownlint.skip=true -Dmaven.antrun.skip=true -DskipCheckoutIfExists=true"
