# Shelly (https://github.com/nullstacks/shelly), an SSH/SFTP client for Android.
#
# Single-module Gradle project: Kotlin + Jetpack Compose, compileSdk 35, JVM target 17, Gradle 8.13 via the
# wrapper, Android Gradle Plugin 8.13.2. The interesting code for a scanner is the crypto and protocol layer:
# JSch 2.28.8 for SSH/SFTP and BouncyCastle bcprov-jdk18on 1.87 underneath it, plus the on-device Ed25519 key
# generation and the Android Keystore-backed store for passwords, private keys and passphrases.
FROM ubuntu:24.04
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

# JDK 17 is what app/build.gradle.kts targets (jvmTarget = JVM_17, source/targetCompatibility 17).
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git unzip openjdk-17-jdk-headless \
    && rm -rf /var/lib/apt/lists/*

# Android command-line tools 24.0, pinned by the SHA-1 published in Google's repository2-3.xml.
ARG ANDROID_TOOLS=17093898
ARG ANDROID_TOOLS_SHA1=004febf4fc1c08a429c3a8bb9811ce5b48c69652
ENV ANDROID_HOME=/opt/android-sdk
ENV ANDROID_SDK_ROOT=/opt/android-sdk
ENV PATH="${PATH}:${ANDROID_HOME}/cmdline-tools/latest/bin:${ANDROID_HOME}/platform-tools"
RUN curl --proto '=https' --tlsv1.2 -fsSL -o /tmp/tools.zip \
      "https://dl.google.com/android/repository/commandlinetools-linux-${ANDROID_TOOLS}_latest.zip" \
    && echo "${ANDROID_TOOLS_SHA1}  /tmp/tools.zip" | sha1sum -c - \
    && mkdir -p "${ANDROID_HOME}/cmdline-tools" \
    && unzip -q /tmp/tools.zip -d "${ANDROID_HOME}/cmdline-tools" \
    && mv "${ANDROID_HOME}/cmdline-tools/cmdline-tools" "${ANDROID_HOME}/cmdline-tools/latest" \
    && rm /tmp/tools.zip \
    && yes | sdkmanager --licenses > /dev/null \
    && sdkmanager "platform-tools" "platforms;android-35" "build-tools;35.0.0" > /dev/null

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Build the debug APK, which pulls every compile and runtime dependency the app needs (Compose, JSch,
# BouncyCastle, AndroidX) and produces the dex/sources the scanner analyses. Also compile the unit-test sources so
# the test runtime is in the Gradle cache before the network is removed.
RUN ./gradlew --no-daemon --console=plain --stacktrace \
      :app:assembleDebug :app:compileDebugUnitTestSources :app:lintDebug || \
    ./gradlew --no-daemon --console=plain --stacktrace :app:assembleDebug

# Warm the test runtime so tests can run offline. A failing test must not abort the build.
RUN ./gradlew --no-daemon --console=plain --continue :app:testDebugUnitTest \
      || echo "WARNING: the warm-up test run reported failures or found no tests"

# The scan runs without network. Force every later Gradle invocation offline so a forgotten --offline cannot stall
# on a repository lookup.
RUN mkdir -p /root/.gradle/init.d \
    && echo 'gradle.startParameter.offline = true' > /root/.gradle/init.d/offline.gradle
