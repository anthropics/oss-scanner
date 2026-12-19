# syntax=docker/dockerfile:1
# RubyGems.org, the Ruby community's gem host: a Ruby on Rails application.
#
# /src    the rubygems.org checkout, with every non-optional Gemfile group installed, config/database.yml copied from
#         config/database.yml.sample, the development and test databases created (development is seeded from
#         db/seeds.rb) and the assets precompiled, which is how the project's CI prepares a checkout.
#
# The services the application needs are inside the image, because a scan has no network and no Docker Compose. They
# are the ones docker-compose.yml starts, on the same ports:
#   PostgreSQL 18    127.0.0.1:5432    user postgres, any password (trust authentication)
#   Memcached        127.0.0.1:11211
#   OpenSearch 3.7   127.0.0.1:9200    single node, security plugin disabled
# There is no init system in the container. Run `rubygems-services-start` first; it is safe to run again.
# `rubygems-services-stop` stops all three. OpenSearch starts with no indexes every time: the tests create their own,
# and the development server needs `bin/rails searchkick:reindex CLASS=Rubygem` once after the services are up.
#
# Run things as the maintainers do, from /src:
#   bin/rails test test/models/api_key_test.rb     one test file
#   bin/rails test                                 everything except the system tests
#   bin/rails test:system                          system tests, in headless Chromium through Playwright
#   bin/rails server                               the development server, at http://localhost:3000
#
# Not in the image: the optional `avo` Gemfile group. avo-advanced comes from a private gem server and needs a licence
# key. The admin area runs on the open-source Avo instead, and tests that need Avo Pro skip themselves, as they do in
# the project's CI for forks.
FROM docker.io/library/node:24-trixie-slim AS node
FROM docker.io/opensearchproject/opensearch:3.7.0 AS opensearch
FROM docker.io/library/debian:trixie-slim

SHELL ["/bin/bash", "-o", "errexit", "-o", "pipefail", "-c"]

# LANG makes PostgreSQL create its cluster with UTF-8 encoding. The npm settings keep npx (used by bin/playwright and
# bin/prettier) working from its cache once the network is gone.
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    BUNDLE_JOBS=8 \
    BUNDLE_RETRY=3 \
    PLAYWRIGHT_BROWSERS_PATH=/opt/playwright-browsers \
    npm_config_cache=/opt/npm-cache \
    npm_config_prefer_offline=true \
    npm_config_update_notifier=false

# Build tools and the libraries Ruby and the native gems compile against.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
         ca-certificates curl git procps tzdata file unzip xz-utils \
         build-essential autoconf bison pkg-config \
         libssl-dev libyaml-dev zlib1g-dev libffi-dev libgmp-dev libreadline-dev \
         memcached postgresql-common \
    && rm -rf /var/lib/apt/lists/*

# PostgreSQL 18 from the PostgreSQL project's own apt repository; Debian 13 ships 17. Local connections are trusted,
# like POSTGRES_HOST_AUTH_METHOD=trust in docker-compose.yml, so the passwords in config/database.yml.sample work.
RUN /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh -y \
    && apt-get install -y --no-install-recommends postgresql-18 libpq-dev \
    && rm -rf /var/lib/apt/lists/* \
    && printf '%s\n' \
         'local all all              trust' \
         'host  all all 127.0.0.1/32 trust' \
         'host  all all ::1/128      trust' \
         > /etc/postgresql/18/main/pg_hba.conf

# OpenSearch, taken whole from the image docker-compose.yml uses (it bundles its own JDK), run as its own user because
# it refuses to run as root. The settings are the ones docker-compose.yml passes in the environment.
RUN useradd --system --user-group --home-dir /usr/share/opensearch --shell /usr/sbin/nologin opensearch \
    && install -d -o opensearch -g opensearch /var/lib/opensearch /var/log/opensearch
COPY --from=opensearch --chown=opensearch:opensearch /usr/share/opensearch /usr/share/opensearch
COPY --chown=opensearch:opensearch <<'YML' /usr/share/opensearch/config/opensearch.yml
cluster.name: rubygems
network.host: _local_
discovery.type: single-node
plugins.security.disabled: true
node.store.allow_mmap: false
cluster.routing.allocation.disk.threshold_enabled: false
path.data: /var/lib/opensearch
path.logs: /var/log/opensearch
YML
COPY --chown=opensearch:opensearch <<'OPTIONS' /usr/share/opensearch/config/jvm.options.d/scanner.options
-Xms512m
-Xmx512m
-Dopensearch.cgroups.hierarchy.override=/
OPTIONS

# Builds the Ruby that the checkout pins in .ruby-version. The Gemfile requires exactly that version, so a Ruby
# update in rubygems.org needs no change here. There is no Rust toolchain, so this Ruby has no YJIT; the application
# only turns YJIT on when it is present (config/initializers/yjit.rb).
COPY .ruby-version /tmp/.ruby-version
RUN git clone --depth 1 https://github.com/rbenv/ruby-build.git /tmp/ruby-build \
    && RUBY_CONFIGURE_OPTS=--disable-install-doc MAKE_OPTS="-j$(nproc)" \
       /tmp/ruby-build/bin/ruby-build "$(sed 's/^ruby-//' /tmp/.ruby-version | tr -d '[:space:]')" /usr/local \
    && rm -rf /tmp/ruby-build /tmp/.ruby-version \
    && ruby --version

# Node and npm, for npx.
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/npm
RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx

COPY --chmod=0755 <<'SH' /usr/local/bin/rubygems-services-start
#!/bin/sh
# Starts PostgreSQL, Memcached and OpenSearch on their default loopback ports. Safe to run again.
set -e
pg="$(ls /etc/postgresql)"

# OpenSearch needs the container's own hostname to resolve, and a container without a network has no entry for it.
getent hosts "$(hostname)" >/dev/null 2>&1 || echo "127.0.0.1 $(hostname)" >> /etc/hosts || true

pg_ctlcluster "$pg" main status >/dev/null 2>&1 || pg_ctlcluster "$pg" main start
pgrep -x memcached >/dev/null || memcached -d -u memcache -l 127.0.0.1 -m 128

if ! pgrep -u opensearch >/dev/null; then
    # Lucene's lock files do not survive the copy between image layers, so OpenSearch starts empty every time.
    find /var/lib/opensearch -mindepth 1 -delete
    # The official image logs to the console only, so its output is kept in a file. The two variables are the ones
    # that image sets: its bundled JDK, and the native libraries of its k-NN plugins.
    runuser -u opensearch -- env \
        OPENSEARCH_JAVA_HOME=/usr/share/opensearch/jdk \
        LD_LIBRARY_PATH=/usr/share/opensearch/plugins/opensearch-knn/lib:/usr/share/opensearch/plugins/opensearch-neural-search/lib \
        sh -c 'setsid /usr/share/opensearch/bin/opensearch >> /var/log/opensearch/opensearch.log 2>&1 < /dev/null &'
fi

until pg_isready -q; do sleep 0.5; done
tries=0
until curl -fsS -o /dev/null "http://127.0.0.1:9200/_cluster/health?wait_for_status=yellow&timeout=1s" 2>/dev/null; do
    tries=$((tries + 1))
    if [ "$tries" -gt 180 ]; then
        echo "OpenSearch did not start; see /var/log/opensearch/opensearch.log" >&2
        exit 1
    fi
    sleep 1
done
SH

COPY --chmod=0755 <<'SH' /usr/local/bin/rubygems-services-stop
#!/bin/sh
# Stops what rubygems-services-start started.
pg="$(ls /etc/postgresql)"
pg_ctlcluster --mode fast "$pg" main stop >/dev/null 2>&1 || true
pkill -x memcached 2>/dev/null || true
if pkill -u opensearch 2>/dev/null; then
    tries=0
    while pgrep -u opensearch >/dev/null; do
        tries=$((tries + 1))
        [ "$tries" -le 120 ] || pkill -KILL -u opensearch
        sleep 0.5
    done
fi
exit 0
SH

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# RubyGems and Bundler at the version Gemfile.lock was bundled with, as bin/setup does, then the locked gems.
RUN ruby -rbundler -e 'v = Bundler::LockfileParser.bundled_with; exec("gem", "update", "--system", v, "--no-document") if v && v != Gem::VERSION' \
    && BUNDLE_FROZEN=true bundle install \
    && cp config/database.yml.sample config/database.yml

# Chromium and its system libraries, for the system tests. bin/playwright runs the Playwright CLI at the version that
# matches the playwright-ruby-client gem through npx, which leaves the package in the npm cache for later offline runs.
# bin/prettier (JavaScript formatting) goes through npx too, so cache it as well.
RUN bin/playwright install --with-deps chromium \
    && rm -rf /var/lib/apt/lists/* \
    && (npm_config_yes=true bin/prettier --version || echo "WARNING: could not cache prettier")

# What CI runs to prepare a checkout: creates rubygems_development and rubygems_test, loads db/schema.rb into both,
# seeds development, and builds the Tailwind stylesheet and the other assets.
RUN rubygems-services-start \
    && bundle exec rake db:setup assets:precompile \
    && rubygems-services-stop

# Smoke-test the image the way a scan will use it, without letting a failing test abort the build: a model test
# (PostgreSQL), the gem push integration test, and a system test that drives Chromium and searches OpenSearch.
RUN rubygems-services-start \
    && (PARALLEL_WORKERS=2 timeout 900 bin/rails test \
          test/models/api_key_test.rb test/integration/push_test.rb test/system/search_test.rb \
        || echo "WARNING: smoke tests reported failures") \
    && rubygems-services-stop
