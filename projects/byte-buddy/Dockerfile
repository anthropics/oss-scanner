# Byte Buddy (https://github.com/raphw/byte-buddy), a code generation and manipulation library for the JVM.
# Built with the Maven wrapper on JDK 21; the java21-compatibility profile activates itself on this JDK.
FROM eclipse-temurin:21-jdk-noble
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

# Resolve Maven Central through Google's mirror, which does not rate limit bulk downloads the way
# repo.maven.apache.org does. Maven reads the mirror from settings.xml, the Maven wrapper from MVNW_REPOURL, and Gradle
# from an init script that rewrites mavenCentral() and puts the mirror ahead of the plugin portal (which otherwise
# redirects to Maven Central). The files stay in the image, so that later offline runs find artifacts under the same
# repository id they were downloaded from.
ENV MVNW_REPOURL=https://maven-central.storage-download.googleapis.com/maven2
RUN mkdir -p /root/.m2 /root/.gradle/init.d \
    && printf '%s\n' \
      '<settings>' \
      '  <mirrors>' \
      '    <mirror>' \
      '      <id>google-maven-central</id>' \
      '      <mirrorOf>central</mirrorOf>' \
      '      <url>https://maven-central.storage-download.googleapis.com/maven2/</url>' \
      '    </mirror>' \
      '  </mirrors>' \
      '</settings>' > /root/.m2/settings.xml \
    && printf '%s\n' \
      "def mirror = 'https://maven-central.storage-download.googleapis.com/maven2/'" \
      'def redirect = { RepositoryHandler handler ->' \
      '    handler.configureEach { repo ->' \
      "        if (repo instanceof MavenArtifactRepository && repo.url.toString().startsWith('https://repo.maven.apache.org/maven2')) {" \
      '            repo.url = mirror' \
      '        }' \
      '    }' \
      '}' \
      'beforeSettings { settings ->' \
      '    settings.pluginManagement.repositories {' \
      '        maven { url mirror }' \
      '        gradlePluginPortal()' \
      '    }' \
      '}' \
      'allprojects {' \
      '    redirect(buildscript.repositories)' \
      '    redirect(repositories)' \
      '}' > /root/.gradle/init.d/maven-central-mirror.gradle

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Compile every module, including the Jazzer fuzzing harnesses (-Pfuzz), and install into the image's local
# repository so that later offline builds of a single module can resolve its sibling modules. This also runs the
# Gradle build of byte-buddy-gradle-plugin once, so that Gradle and its dependencies are cached.
RUN ./mvnw --batch-mode --no-transfer-progress -Pfuzz -DskipTests install

# Run all tests, including the integration tests, while there is a network, so that every test dependency and
# Surefire provider is cached. Test failures neither stop the reactor (so that later modules still resolve what they
# need) nor abort the build.
RUN ./mvnw --batch-mode --no-transfer-progress -Pfuzz -Pintegration -Dmaven.test.failure.ignore=true verify \
    || echo "WARNING: the build reported failures"

# The scan has no network. Make every later Maven run offline.
RUN echo "-o" >> /src/.mvn/maven.config

# Show that every module, including the Gradle build, still builds offline, and that a test runs with what the image
# holds.
RUN ./mvnw --batch-mode --no-transfer-progress -Pfuzz -DskipTests install \
    || echo "WARNING: the offline build reported failures"
RUN ./mvnw --batch-mode --no-transfer-progress -pl byte-buddy-dep test -Dtest='ByteBuddyTest' \
    || echo "WARNING: the offline test run reported failures"
