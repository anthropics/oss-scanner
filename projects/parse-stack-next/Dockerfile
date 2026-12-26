# parse-stack-next: Ruby client SDK for Parse Server.
#
# /src    the checkout, with every Gemfile group installed.
#
# The integration suite needs Parse Server, MongoDB (single-node replica set) and Redis. The project runs them with
# docker-compose; here they are installed in the image, on the same ports and with the same public test credentials.
# There is no init system in the container, so start them first. It is safe to run again:
#   parse-stack-services start          # also: stop, status
#
# Run the tests from /src:
#   bundle exec rake test:unit                              # no services needed
#   bundle exec rake test:integration                       # needs the services
#   bundle exec rake test:integration TEST_PATTERN=webhook  # only files whose path matches
#   bundle exec ruby -Ilib:test test/lib/parse/<file>_test.rb
#
# Expected without a network:
#   - Atlas Search and vector search integration tests skip: they need MongoDB Atlas Local, which is not in this image.
#   - Four unit tests in embeddings_local_http_test.rb and embeddings_cache_test.rb fail: they do a DNS lookup.
#   - docker_integration_test.rb#test_docker_containers_are_running fails: it lists the docker-compose containers.
#   - transaction_integration_test.rb fails now and then: Parse Server can answer a parallel transaction with a
#     transient error (NoSuchTransaction). Run it again.
FROM parseplatform/parse-server:9.12.0 AS parse-server
# mongod is copied out of this image, so its base must not need a newer glibc than the final stage has.
FROM mongo:9.0.2-noble AS mongo
FROM node:24-trixie-slim AS node

FROM ruby:3.4-trixie

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    BUNDLE_JOBS=8 \
    BUNDLE_RETRY=3 \
    PARSE_TEST_MONGO_URI="mongodb://admin:password@localhost:29017/parse_stack_next_it?authSource=admin&directConnection=true"

RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates git build-essential pkg-config procps curl openssl \
      libcurl4t64 libyaml-dev libffi-dev \
      redis-server ffmpeg socat \
    && rm -rf /var/lib/apt/lists/*

COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=parse-server /parse-server /parse-server
COPY --from=mongo /usr/bin/mongod /usr/bin/mongosh /usr/local/bin/

COPY --chmod=755 <<'SH' /usr/local/bin/parse-stack-services
#!/bin/bash
# Start, stop or report the services the integration suite talks to. Settings mirror
# scripts/docker/docker-compose.test.yml.
set -euo pipefail
RUN=/var/lib/parse-stack-services
mkdir -p "$RUN/mongo"

wait_for() { # wait_for <what> <command...>
  local what=$1; shift
  for _ in $(seq 120); do "$@" >/dev/null 2>&1 && return 0; sleep 0.5; done
  echo "$what did not start; see $RUN/*.log" >&2; return 1
}
mongo_ready() {
  mongosh --quiet --port 29017 -u admin -p password --authenticationDatabase admin \
    --eval 'if (!db.hello().isWritablePrimary) quit(1)'
}
redis_ready() { [ "$(redis-cli -p 29379 ping)" = PONG ]; }
parse_ready() { curl -fsS http://127.0.0.1:29337/parse/health; }

start_mongo() {
  mongo_ready >/dev/null 2>&1 && return 0
  [ -f "$RUN/keyfile" ] || { openssl rand -base64 756 > "$RUN/keyfile"; chmod 400 "$RUN/keyfile"; }
  mongod --replSet rs0 --keyFile "$RUN/keyfile" --bind_ip 127.0.0.1 --port 29017 --dbpath "$RUN/mongo" \
    --wiredTigerCacheSizeGB 1 --fork --logpath "$RUN/mongo.log" --logappend >/dev/null
  if [ ! -f "$RUN/mongo-initialized" ]; then
    # First start: the localhost exception allows creating the replica set and the root user.
    mongosh --quiet --port 29017 --eval '
      rs.initiate({_id: "rs0", members: [{_id: 0, host: "localhost:29017"}]});
      while (!db.hello().isWritablePrimary) sleep(200);
      db.getSiblingDB("admin").createUser({user: "admin", pwd: "password", roles: ["root"]});' >/dev/null
    touch "$RUN/mongo-initialized"
  fi
  wait_for MongoDB mongo_ready
}
start_redis() {
  redis_ready >/dev/null 2>&1 && return 0
  redis-server --port 29379 --bind 127.0.0.1 --save "" --appendonly no --daemonize yes \
    --logfile "$RUN/redis.log" >/dev/null
  wait_for Redis redis_ready
}
start_parse() {
  parse_ready >/dev/null 2>&1 && return 0
  # Parse Server calls the webhook tests' in-process server by this name. /etc/hosts is read-only during docker build.
  grep -q host.docker.internal /etc/hosts \
    || { echo "127.0.0.1 host.docker.internal" >> /etc/hosts; } 2>/dev/null || true
  # As in the compose file, Parse Server listens on 1337 (its test email adapter expects that) and is published on 29337.
  PORT=1337 \
  PARSE_SERVER_APPLICATION_ID=psnextItAppId \
  PARSE_SERVER_MASTER_KEY=psnextItMasterKey \
  PARSE_SERVER_REST_API_KEY=psnext-it-rest-key \
  PARSE_SERVER_WEBHOOK_KEY=psnext-it-webhook-key \
  PARSE_SERVER_DATABASE_URI="$PARSE_TEST_MONGO_URI" \
  PARSE_SERVER_ANALYTICS_ADAPTER=/parse-server/cloud/analytics-adapter.js \
  PARSE_CACHE_REDIS_URL=redis://127.0.0.1:29379/1 \
  PARSE_CACHE_REDIS_TTL_MS=30000 \
    setsid sh -c 'echo $$ > "$1/parse.pid"; cd /parse-server; exec sh /src/scripts/start-parse.sh' sh "$RUN" \
    >> "$RUN/parse.log" 2>&1 < /dev/null &
  setsid socat TCP4-LISTEN:29337,bind=127.0.0.1,fork,reuseaddr TCP4:127.0.0.1:1337 >/dev/null 2>&1 < /dev/null &
  wait_for "Parse Server" parse_ready
}
stop_parse() {
  [ -f "$RUN/parse.pid" ] || return 0
  pkill -f 'socat TCP4-LISTEN:29337' || true
  local pid; pid=$(cat "$RUN/parse.pid")
  kill "$pid" 2>/dev/null || true
  for _ in $(seq 40); do kill -0 "$pid" 2>/dev/null || break; sleep 0.25; done
  kill -9 "$pid" 2>/dev/null || true
  rm -f "$RUN/parse.pid"
}

case "${1:-start}" in
  start) start_mongo; start_redis; start_parse; echo "MongoDB, Redis and Parse Server are running" ;;
  stop)
    stop_parse
    redis-cli -p 29379 shutdown nosave >/dev/null 2>&1 || true
    mongod --shutdown --dbpath "$RUN/mongo" >/dev/null 2>&1 || true ;;
  start-parse) start_parse ;;
  stop-parse) stop_parse ;;
  status)
    for s in mongo redis parse; do "${s}_ready" >/dev/null 2>&1 && echo "$s: up" || echo "$s: down"; done ;;
  logs) tail -n "${2:-50}" "$RUN/parse.log" ;;
  *) echo "usage: parse-stack-services start|stop|status|logs" >&2; exit 2 ;;
esac
SH

# The test helpers manage the Parse Server container through the docker command line. There is no Docker here, so this
# stand-in maps the few subcommands they use onto the local services.
COPY --chmod=755 <<'SH' /usr/local/bin/docker
#!/bin/bash
NAME=psnext-it-server
case "${1:-}" in
  --version) echo "docker stand-in for the parse-stack-next test suite" ;;
  ps) curl -fsS http://127.0.0.1:29337/parse/health >/dev/null 2>&1 && echo "$NAME" || true ;;
  start) exec parse-stack-services start-parse ;;
  stop) exec parse-stack-services stop-parse ;;
  restart) parse-stack-services stop-parse; exec parse-stack-services start-parse ;;
  logs) exec parse-stack-services logs ;;
  exec) shift 2; exec "$@" ;;
  *) echo "docker stand-in: '$*' is not supported in this image" >&2; exit 1 ;;
esac
SH

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

RUN bundle install

# Parse Server loads the suite's cloud code and test adapters from here.
RUN rm -rf /parse-server/cloud && ln -s /src/test/cloud /parse-server/cloud

# Create the database, then smoke-test the image. The services must start; a failing test does not abort the build.
RUN parse-stack-services start \
    && (bundle exec rake test:unit TEST_PATTERN=pipeline_security \
        && bundle exec rake test:integration TEST_PATTERN=acl_basic \
        || echo "WARNING: smoke tests reported failures") \
    && parse-stack-services stop
