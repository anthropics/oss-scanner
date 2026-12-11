# IntraCherche: Java 21 / Spring Boot backend, Vue 3 front end, Python (FastAPI) services.
FROM debian:trixie
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git build-essential openjdk-21-jdk-headless maven \
      nodejs npm python3 python3-pip python3-venv pipx \
    && rm -rf /var/lib/apt/lists/*

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Front end (served by the JAR).
RUN cd src/ui-vue && npm ci && npm run build

# Backend: fetch every dependency now (no network afterwards), build with debug info, keep tests runnable.
RUN mvn -B -q -DskipTests package \
    && (mvn -B -q test || echo "WARNING: mvn tests reported failures")

# Python services: dependencies from each service's lockfile.
RUN pipx install uv && PATH="$PATH:/root/.local/bin" \
    && for s in ner-service ocr-service embedding-service reranker-service; do \
         (cd "$s" && uv sync --frozen) || echo "WARNING: uv sync failed for $s"; \
       done

# Check that tests can run offline, as they will after the build (never fatal).
RUN (mvn -B -o -q test || echo "WARNING: offline mvn test failed")
