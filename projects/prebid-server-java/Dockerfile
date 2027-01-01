FROM maven:3.9-eclipse-temurin-25

COPY . /src
WORKDIR /src
# Run a small unit test during packaging to cache the Surefire provider for offline tests.
RUN mvn -B -ntp -Dcheckstyle.skip -Dtest=EventBufferTest package
