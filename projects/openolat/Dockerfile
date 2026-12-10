# syntax=docker/dockerfile:1
# OpenOlat with PostgreSQL and Tomcat in one image. `openolat-start` runs it on http://localhost:8088/.
FROM eclipse-temurin:25-jdk-noble

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ARG MAVEN_VERSION=3.9.16
ARG MAVEN_SHA512=831a8591fe20c8243b1dbe7d71e3244f31d1665b0804b2e825e38cbbe5ce0cafb8338851f90780735568773e0a6cd07bbec107cda0b896b008b861075358b6f6
ARG TOMCAT_VERSION=11.0.30
ARG TOMCAT_SHA512=52d494ecbae8359a086cca3cf5c378ca1fbecd226d1faa15df9d6c43947edbdaf392e56526ab14806628f97b014063f3849f11de6df61727c1a359eb5f2feec3
ARG PLAYWRIGHT_VERSION=1.48.0

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    TZ=Europe/Zurich \
    MAVEN_OPTS="-Xmx3g" \
    CATALINA_HOME=/opt/tomcat \
    CATALINA_PID=/opt/tomcat/temp/tomcat.pid \
    CATALINA_OPTS="-Xmx2g -XX:MaxMetaspaceSize=768m -Djava.awt.headless=true -Duser.timezone=Europe/Zurich" \
    PLAYWRIGHT_BROWSERS_PATH=/opt/ms-playwright \
    PATH=/opt/playwright-venv/bin:/opt/maven/bin:/opt/tomcat/bin:$PATH

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
         ca-certificates curl git unzip tzdata postgresql python3 python3-venv \
    && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL "https://archive.apache.org/dist/maven/maven-3/${MAVEN_VERSION}/binaries/apache-maven-${MAVEN_VERSION}-bin.tar.gz" -o /tmp/maven.tgz \
    && echo "${MAVEN_SHA512}  /tmp/maven.tgz" | sha512sum -c - \
    && mkdir /opt/maven && tar -xzf /tmp/maven.tgz -C /opt/maven --strip-components=1 \
    && curl -fsSL "https://archive.apache.org/dist/tomcat/tomcat-11/v${TOMCAT_VERSION}/bin/apache-tomcat-${TOMCAT_VERSION}.tar.gz" -o /tmp/tomcat.tgz \
    && echo "${TOMCAT_SHA512}  /tmp/tomcat.tgz" | sha512sum -c - \
    && mkdir /opt/tomcat && tar -xzf /tmp/tomcat.tgz -C /opt/tomcat --strip-components=1 \
    && rm -rf /tmp/*.tgz /opt/tomcat/webapps/*

# Headless Chromium for driving the web UI. The venv is first on PATH, so `python3` can import playwright.
RUN python3 -m venv /opt/playwright-venv \
    && pip install --no-cache-dir "playwright==${PLAYWRIGHT_VERSION}" \
    && playwright install --with-deps chromium \
    && rm -rf /var/lib/apt/lists/*

# Tomcat 11 limits form fields and multipart parts by default; OpenOlat forms and uploads need more.
COPY <<'EOF' /opt/tomcat/conf/server.xml
<Server port="8005" shutdown="SHUTDOWN">
  <Service name="Catalina">
    <Connector port="8088" URIEncoding="UTF-8" maxParameterCount="-1" maxPartCount="-1" />
    <Engine name="Catalina" defaultHost="localhost">
      <Host name="localhost" appBase="webapps" autoDeploy="false" />
    </Engine>
  </Service>
</Server>
EOF

# Tomcat's lib/ is on the classpath, where OpenOlat looks for olat.local.properties.
COPY <<'EOF' /opt/tomcat/lib/olat.local.properties
userdata.dir=/opt/olatdata
db.vendor=postgresql
db.name=openolat
db.user=openolat
db.pass=openolat
db.host.port=5432
server.domainname=localhost
server.port=8088
server.port.ssl=0
smtp.host=disabled
restapi.enable=true
EOF

# Starts PostgreSQL and Tomcat (as user openolat). Redeploys when /src/target has a WAR newer than the deployed one.
COPY <<'EOF' /usr/local/bin/openolat-start
#!/bin/bash
set -euo pipefail
service postgresql start > /dev/null
curl -sf -o /dev/null http://localhost:8088/dmz/ && exit 0
WAR="$(ls -t /src/target/openolat-lms-*.war | head -1)"
ROOT=/opt/tomcat/webapps/ROOT
if [ "${WAR}" -nt "${ROOT}/.deployed" ]; then
  rm -rf "${ROOT}" /opt/tomcat/work/*
  unzip -q "${WAR}" -d "${ROOT}" && touch "${ROOT}/.deployed"
  chown -R openolat /opt/tomcat /opt/olatdata
fi
runuser -u openolat -- /opt/tomcat/bin/catalina.sh start > /dev/null
for _ in $(seq 600); do
  curl -sf -o /dev/null http://localhost:8088/dmz/ && { echo "OpenOlat is up on http://localhost:8088/"; exit 0; }
  sleep 1
done
tail -n 100 /opt/tomcat/logs/catalina.out >&2
exit 1
EOF

COPY <<'EOF' /usr/local/bin/openolat-stop
#!/bin/bash
[ -f "${CATALINA_PID}" ] && runuser -u openolat -- /opt/tomcat/bin/catalina.sh stop 60 -force > /dev/null
service postgresql stop > /dev/null
exit 0
EOF

RUN chmod 0755 /usr/local/bin/openolat-* \
    && useradd --create-home openolat \
    && mkdir /opt/olatdata

COPY . /src
WORKDIR /src

RUN mvn -B -ntp -Ptomcat -DskipTests package

# The JUnit tests (-Dwith-postgresql) create and drop their own database "olattest" as postgres/postgres.
# Two test classes run here only to cache the test plugins for `mvn -o`; failures do not fail the build.
RUN service postgresql start \
    && runuser -u postgres -- psql -q -v ON_ERROR_STOP=1 \
         -c "ALTER USER postgres PASSWORD 'postgres'" \
         -c "CREATE USER openolat PASSWORD 'openolat'" \
         -c "CREATE DATABASE openolat OWNER openolat" \
    && (mvn -B -ntp -Ptomcat -Dwith-postgresql -Dtest=StringHelperTest,IdentityDAOTest \
          -Dsurefire.failIfNoSpecifiedTests=false test || echo "WARNING: tests failed") \
    && service postgresql stop

# First start: OpenOlat creates its database schema and the default administrator, so later starts are faster.
RUN openolat-start && openolat-stop
