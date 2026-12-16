# Apache Tika (https://github.com/apache/tika), main branch (4.x).
# Built with the Maven wrapper on JDK 17, the JDK of the project's primary CI build.
FROM eclipse-temurin:17-jdk-noble
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# The external programs Tika can run on document content. CI installs ffmpeg, exiftool and
# tesseract; the rest are what the tika-full Docker image and the optional parsers use.
RUN apt-get update && apt-get install -y --no-install-recommends \
      git ca-certificates curl unzip \
      file binutils \
      ffmpeg libimage-exiftool-perl \
      tesseract-ocr tesseract-ocr-eng \
      gdal-bin imagemagick poppler-utils \
      fonts-liberation fonts-freefont-ttf \
    && (apt-get install -y --no-install-recommends unrar || echo "WARNING: unrar not installed") \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

ENV MAVEN_ARGS="--batch-mode --no-transfer-progress"

# annotationProcessorPaths resolves from the local repository, not the reactor, so the
# processor has to be installed before any parallel build.
RUN ./mvnw install -Pfast -pl :tika-annotation-processor -am -q

# Compile and install every module (no tests) into /root/.m2, so that a later offline build
# of one module resolves its siblings, the plugin zips and the forked-JVM classpaths.
RUN ./mvnw clean install -Pfast -T1C

# Run the unit tests while there is a network: this caches Surefire's providers, checkstyle
# and spotless, and shows the image works. Bounded, and a failure does not abort the build.
# The container-backed integration tests (Solr, OpenSearch, Kafka, S3, ...) need Docker and
# are left out.
RUN timeout 22m ./mvnw install -T1C -Dmaven.test.failure.ignore=true \
      -pl '!:tika-pipes-integration-tests,!:tika-pipes-es-integration-tests,!:tika-pipes-opensearch-integration-tests,!:tika-pipes-qdrant-integration-tests,!:tika-pipes-solr-integration-tests,!:tika-pipes-kafka-integration-tests,!:tika-pipes-s3-integration-tests' \
    || echo "WARNING: the unit test run failed or was cut off"

# tika-server runs from its unzipped distribution (jar plus lib/ and plugins/), not from target/.
RUN unzip -q -d /opt/tika-server tika-server/tika-server-standard/target/tika-server-standard-*.zip

# The scan has no network: make every later Maven run offline, without touching the checkout.
RUN printf '%s\n' '<settings>' '  <offline>true</offline>' '</settings>' > /root/.m2/settings.xml

# Show that a module builds and a test runs offline with what the image holds.
RUN ./mvnw clean test -pl tika-core -Dtest=MimeDetectionTest
