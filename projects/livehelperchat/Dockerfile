# syntax=docker/dockerfile:1
# Live Helper Chat (single-container adaptation of docker-standalone/docker-compose-goserver.yml).
#
# /src            the livehelperchat git checkout (the repository named in project.yaml)
# /src/lhc_web    the web root served by Nginx + PHP-FPM 8.5, with Composer dependencies and the
#                 `lhcphpresque` and `nodejshelper` extensions installed and configured
#
# Services bundled in this image (matching docker-compose-goserver.yml on 127.0.0.1):
#   nginx         http://127.0.0.1/ (serves /src/lhc_web, FastCGI to PHP-FPM, proxies /socketcluster/)
#   php-fpm       127.0.0.1:9000 (PHP 8.5 with LHC extensions and Redis session storage)
#   lhcnodejs     127.0.0.1:8000 (Go WebSocket/SocketCluster server from NodeJS-Helper, /health-check)
#   php-resque    background queue worker talking to Redis db 1
#   redis-server  127.0.0.1:6379 (PHP sessions, Go WebSocket bus on db 0, Resque queue on db 1)
#   mariadb       127.0.0.1:3306 (database `lhc`, user `lhc`, password `lhc`)
#
# Start all services with `lhc-start` and stop them with `lhc-stop`.
# Default accounts seeded during install:
#   admin / admin         Administrators group (full permissions)
#   operator / operator   Operators group (assigned to Support department)
#   (anonymous)           visitor widget / public endpoints

############################
# Stage 1: Build Go WebSocket server (golhchelper) & fetch NodeJS-Helper extension
############################
FROM golang:1.26-alpine AS go-builder

RUN apk add --no-cache git \
    && git clone --depth 1 https://github.com/LiveHelperChat/NodeJS-Helper.git /opt/NodeJS-Helper

WORKDIR /opt/NodeJS-Helper/nodejshelper/serversc/go-server

ENV CGO_ENABLED=0 \
    GOFLAGS= \
    GOTOOLCHAIN=local

RUN go mod download \
    && go build -mod=mod -trimpath -ldflags="-s -w" -o /out/lhcnodejs .

############################
# Stage 2: Compile PHP 8.5 extensions (same stack as docker-standalone/Dockerfiles/php)
############################
FROM php:8.5-fpm AS php-builder

ARG DEBIAN_FRONTEND=noninteractive

# Build dependencies + Sury repo (needed for libc-client-dev)
RUN apt-get update && apt-get install -y --no-install-recommends \
        wget gnupg lsb-release ca-certificates curl \
        zlib1g-dev libzip-dev libonig-dev libpng-dev libwebp-dev \
        libjpeg62-turbo-dev libxpm-dev libfreetype6-dev \
        libkrb5-dev libldap2-dev libssl-dev \
        libmagickwand-dev libheif-dev unixodbc-dev \
    && wget -qO - https://packages.sury.org/php/README.txt | bash \
    && apt-get update \
    && apt-get install -y --no-install-recommends libc-client-dev \
    && rm -rf /var/lib/apt/lists/*

# Core extensions
RUN docker-php-ext-configure gd --with-webp --with-jpeg --with-xpm --with-freetype \
    && docker-php-ext-install -j"$(nproc)" gd sockets bcmath pcntl zip mbstring mysqli pdo pdo_mysql ldap

# PECL extensions (imap separately so the -D options only apply to it)
RUN pecl channel-update pecl.php.net \
    && pecl install sqlsrv pdo_sqlsrv imagick redis \
    && pecl install -D 'with-kerberos="yes" with-imap-ssl="yes"' imap \
    && docker-php-ext-enable sqlsrv pdo_sqlsrv imagick redis imap

# Work out which runtime packages the compiled extensions need
RUN set -eux; \
    find /usr/local/lib/php/extensions -name '*.so' -exec ldd {} + \
      | awk '/=>/ {print $3}' | sort -u \
      | xargs -r readlink -f \
      | xargs -r dpkg-query -S 2>/dev/null \
      | cut -d: -f1 | sort -u > /tmp/runtime-deps.txt; \
    cat /tmp/runtime-deps.txt

############################
# Stage 3: Single-container runtime
############################
FROM php:8.5-fpm

ENV DEBIAN_FRONTEND=noninteractive \
    COMPOSER_ALLOW_SUPERUSER=1 \
    COMPOSER_NO_INTERACTION=1 \
    COMPOSER_MEMORY_LIMIT=-1 \
    LHC_SECRET_HASH=lhc-oss-scanner-secret-hash \
    LHC_PUBLIC_PORT=80 \
    LHC_NODE_JS_PORT=80 \
    LHC_NODE_JS_SECURE=0 \
    LHC_NODEJS_TRACK_VISITORS=0 \
    LHC_WEBHOOKS_ENABLED=1 \
    LHC_RESQUE_WORKERS_COUNT=2 \
    LHC_RESQUE_QUEUE=* \
    REDIS_HOST=127.0.0.1 \
    REDIS_PORT=6379 \
    REDIS_DB=0 \
    REDIS_BACKEND=127.0.0.1:6379 \
    REDIS_BACKEND_DB=1

# Sury repo (for libc-client2007e) + Microsoft repo (for msodbcsql18 / mssql-tools18)
RUN apt-get update && apt-get install -y --no-install-recommends wget gnupg lsb-release ca-certificates curl \
    && wget -qO - https://packages.sury.org/php/README.txt | bash \
    && curl -fsSL https://packages.microsoft.com/keys/microsoft-rolling.asc | gpg --dearmor -o /usr/share/keyrings/microsoft-prod.gpg \
    && curl -fsSL https://packages.microsoft.com/config/debian/13/prod.list -o /etc/apt/sources.list.d/mssql-release.list \
    && rm -rf /var/lib/apt/lists/*

COPY --from=php-builder /tmp/runtime-deps.txt /tmp/runtime-deps.txt

# Runtime packages: extension libs, MS ODBC driver + tools, and all local stack services
# (nginx, mariadb, redis, cron). Remove third-party apt repos afterwards so subsequent
# apt-get runs (such as the scanner's tools layer) only contact Debian mirrors.
RUN apt-get update \
    && ACCEPT_EULA=Y apt-get install -y --no-install-recommends \
        $(cat /tmp/runtime-deps.txt) \
        msodbcsql18 mssql-tools18 \
        nginx mariadb-server mariadb-client redis-server cron \
        git unzip procps imagemagick \
    && apt-get purge -y --auto-remove gnupg lsb-release wget \
    && rm -f /etc/apt/sources.list.d/mssql-release.list /etc/apt/sources.list.d/php.sources /etc/apt/sources.list.d/php.list /etc/apt/sources.list.d/sury* \
    && rm -rf /var/lib/apt/lists/* /tmp/runtime-deps.txt

# Copy compiled PHP extensions + ini files from php-builder, Composer, and Go WebSocket server binary
COPY --from=php-builder /usr/local/lib/php/extensions/ /usr/local/lib/php/extensions/
COPY --from=php-builder /usr/local/etc/php/conf.d/ /usr/local/etc/php/conf.d/
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer
COPY --from=go-builder /out/lhcnodejs /usr/local/bin/lhcnodejs

# Verify every required PHP extension is loaded.
RUN php -r 'foreach (["sqlsrv", "pdo_sqlsrv", "imagick", "redis", "imap", "ldap", "mysqli", "pdo_mysql", "gd", "mbstring", "sockets", "bcmath", "pcntl", "zip"] as $ext) { if (!extension_loaded($ext)) { fwrite(STDERR, "missing PHP extension: $ext\n"); exit(1); } }'

# Production-like PHP CLI/FPM configuration. OPcache revalidates on every request so edits to /src
# take effect immediately without restarting PHP-FPM.
COPY <<'EOF' /usr/local/etc/php/conf.d/oss-scanner.ini
memory_limit = 256M
upload_max_filesize = 64M
post_max_size = 64M
error_reporting = E_ALL & ~E_NOTICE & ~E_DEPRECATED & ~E_STRICT
display_errors = Off
log_errors = On
error_log = /var/log/php-error.log
opcache.validate_timestamps = 1
opcache.revalidate_freq = 0
opcache.file_cache_consistency_checks = 1
opcache.interned_strings_buffer = 16
EOF

# PHP-FPM pool overrides adapted from docker-standalone/conf/php-fpm/zz-lhc.conf for single-container 127.0.0.1 Redis.
COPY <<'EOF' /usr/local/etc/php-fpm.d/zz-lhc.conf
[www]
php_value[session.save_handler] = redis
php_value[session.save_path] = "tcp://127.0.0.1:6379?weight=1"
php_value[memory_limit] = 256M
php_value[post_max_size] = 64M
php_value[upload_max_filesize] = 64M
php_admin_value[max_execution_time] = 30
access.log = /dev/null
php_flag[log_errors] = on
php_flag[display_errors] = off
php_value[error_log] = /var/log/php-fpm-error.log
php_value[error_reporting] = E_ALL & ~E_NOTICE & ~E_DEPRECATED & ~E_STRICT
php_admin_value[opcache.validate_timestamps] = 1
php_admin_value[opcache.revalidate_freq] = 0
php_admin_value[opcache.file_cache_consistency_checks] = 1
php_admin_value[opcache.interned_strings_buffer] = 16
pm = dynamic
pm.max_children = 10
pm.start_servers = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 4
pm.max_requests = 500
pm.status_path = /fpm-status
request_terminate_timeout = 30s
EOF

# Nginx configuration adapted from docker-standalone/conf/nginx/nginx.conf and site-nodejs.conf.
COPY <<'EOF' /etc/nginx/nginx.conf
user www-data;
worker_processes 2;

error_log /var/log/nginx/error.log warn;
pid /run/nginx.pid;

events {
    worker_connections 1024;
    use epoll;
    multi_accept on;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';

    access_log off;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    types_hash_max_size 2048;

    server_tokens off;

    gzip on;
    gzip_static on;
    gzip_comp_level 1;
    gzip_min_length 0;
    gzip_types text/css image/x-icon image/bmp application/x-javascript application/javascript text/javascript application/json;
    gzip_proxied any;
    gzip_http_version 1.1;
    gzip_disable "MSIE [1-6]\.";
    gzip_vary on;

    keepalive_timeout 10 10;

    client_max_body_size 128m;
    client_body_buffer_size 128k;
    client_header_buffer_size 128k;
    large_client_header_buffers 4 64k;
    server_names_hash_max_size 4112;
    server_names_hash_bucket_size 128;

    include /etc/nginx/conf.d/*.conf;
}
EOF

COPY <<'EOF' /etc/nginx/conf.d/default.conf
server {
    listen 80 default_server;
    index index.php index.html;
    server_name localhost 127.0.0.1;

    error_log /var/log/nginx/error.log;
    access_log off;
    root /src/lhc_web;

    location ^~ /.well-known/acme-challenge/ {
        default_type "text/plain";
        root /src/lhc_web;
    }

    location = /.well-known/acme-challenge/ {
        return 404;
    }

    location /socketcluster/ {
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_set_header X-NginX-Proxy true;

        proxy_pass http://127.0.0.1:8000/socketcluster/;
        proxy_redirect off;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    location ~* (^(?!(?:(?!(php)).)*/(albums|bin|var|lib|cache|doc|settings|pos|modules)/).*?(index\.php|upgrade\.php)$) {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }

    location ~* \.(gif|jpe?g?|png|bmp|swf|css|js|svg|otf|eot|ttf|woff|map|woff2|mp3|ogg|wasm|wav|pdf|ico|txt)$ {
        access_log off;

        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' '*';
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
            add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization';
            add_header 'Access-Control-Max-Age' 1728000;
            add_header 'Content-Type' 'text/plain; charset=utf-8';
            add_header 'Content-Length' 0;
            return 204;
        }

        if ($request_method = 'GET') {
            add_header 'Access-Control-Allow-Origin' '*';
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
            add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range,Authorization';
            add_header 'Access-Control-Expose-Headers' 'Content-Length,Content-Range';
        }

        expires max;
        root /src/lhc_web;
    }

    location / {
        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' '*';
            add_header 'Access-Control-Allow-Credentials' 'true';
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
            add_header 'Access-Control-Allow-Headers' 'DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Authorization';
            add_header 'Access-Control-Max-Age' 1728000;
            add_header 'Content-Type' 'text/plain charset=UTF-8';
            add_header 'Content-Length' 0;
            return 204;
        }

        rewrite "^(.*)$" "/index.php?$1" last;
    }

    location = /nginx_status {
        stub_status on;
        access_log off;
        allow 127.0.0.1;
        deny all;
    }

    location = /fpm-status {
        access_log off;
        allow 127.0.0.1;
        deny all;
        fastcgi_pass 127.0.0.1:9000;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME /fpm-status;
    }
}
EOF

RUN rm -f /etc/nginx/sites-enabled/default \
    && mkdir -p /var/log/nginx /var/mail/lhc /srv/public \
    && touch /var/log/php-error.log /var/log/php-fpm-error.log /var/log/lhcnodejs.log \
    && chown www-data:www-data /var/log/php-error.log /var/log/php-fpm-error.log /var/mail/lhc \
    && nginx -t \
    && php-fpm -t

# Capture outgoing mail locally so password resets and notifications can be inspected offline.
COPY --chmod=0755 <<'EOF' /usr/sbin/sendmail
#!/bin/sh
cat > "/var/mail/lhc/$(date +%Y%m%d-%H%M%S)-$$.eml"
EOF

# Helpers to start and stop the entire stack (there is no init system in the container).
# Safe to run repeatedly.
COPY --chmod=0755 <<'EOF' /usr/local/bin/lhc-start
#!/bin/sh
set -e

# 1. MariaDB
mkdir -p /run/mysqld && chown mysql:mysql /run/mysqld
mariadb-admin ping --silent >/dev/null 2>&1 || (mysqld_safe >/dev/null 2>&1 &)
until mariadb-admin ping --silent >/dev/null 2>&1; do sleep 0.5; done

# 2. Redis
mkdir -p /var/lib/redis
if ! redis-cli ping >/dev/null 2>&1; then
    redis-server --daemonize yes --bind 127.0.0.1 --port 6379 --dir /var/lib/redis --appendonly yes >/dev/null
    until redis-cli ping >/dev/null 2>&1; do sleep 0.2; done
fi

# 3. PHP-FPM
if ! pgrep -f 'php-fpm: master process' >/dev/null 2>&1; then
    php-fpm -D
    i=0
    while [ "$i" -lt 30 ]; do
        pgrep -f 'php-fpm: master process' >/dev/null 2>&1 && break
        sleep 0.2
        i=$((i + 1))
    done
fi

# 4. Go WebSocket server (golhchelper)
if ! pgrep -x lhcnodejs >/dev/null 2>&1; then
    SECRET_HASH="${LHC_SECRET_HASH:-lhc-oss-scanner-secret-hash}" \
    SOCKETCLUSTER_PORT=8000 \
    SOCKETCLUSTER_PATH=/socketcluster/ \
    STATIC_DIR=/srv/public \
    REDIS_HOST="${REDIS_HOST:-127.0.0.1}" \
    REDIS_PORT="${REDIS_PORT:-6379}" \
    REDIS_DB="${REDIS_DB:-0}" \
    TRACK_VISITORS="${LHC_NODEJS_TRACK_VISITORS:-0}" \
    LOG_LEVEL="${LOG_LEVEL:-info}" \
    ORIGINS="${ORIGINS:-*:*}" \
    STRICT_CHANNEL_BINDING="${STRICT_CHANNEL_BINDING:-true}" \
    RESTRICT_CLIENT_PUBLISH="${RESTRICT_CLIENT_PUBLISH:-false}" \
    SOCKET_SEND_BUFFER="${SOCKET_SEND_BUFFER:-256}" \
    /usr/local/bin/lhcnodejs >> /var/log/lhcnodejs.log 2>&1 &
    i=0
    while [ "$i" -lt 50 ]; do
        curl -fsS http://127.0.0.1:8000/health-check >/dev/null 2>&1 && break
        sleep 0.2
        i=$((i + 1))
    done
fi

# 5. PHP-Resque background worker (only after LHC is installed)
if [ -f /src/lhc_web/settings/settings.ini.php ] && [ -f /src/lhc_web/resque.php ]; then
    if ! pgrep -f 'resque-1\.2:' >/dev/null 2>&1; then
        (cd /src/lhc_web && setpriv --reuid=www-data --regid=www-data --init-groups \
            env REDIS_BACKEND="${REDIS_BACKEND:-127.0.0.1:6379}" \
                REDIS_BACKEND_DB="${REDIS_BACKEND_DB:-1}" \
                INTERVAL=1 COUNT="${LHC_RESQUE_WORKERS_COUNT:-2}" \
                VERBOSE=0 QUEUE="${LHC_RESQUE_QUEUE:-*}" \
            /usr/local/bin/php /src/lhc_web/resque.php >> /src/lhc_web/cache/resque.log 2>&1 &)
    fi
fi

# 6. Nginx
if ! pgrep -x nginx >/dev/null 2>&1; then
    nginx
fi
EOF

COPY --chmod=0755 <<'EOF' /usr/local/bin/lhc-stop
#!/bin/sh
nginx -s quit 2>/dev/null || pkill -x nginx 2>/dev/null || true
pkill -f 'php-fpm: master process' 2>/dev/null || true
pkill -x lhcnodejs 2>/dev/null || true
pkill -f '/src/lhc_web/resque\.php' 2>/dev/null || true
pkill -f 'resque-1\.2:' 2>/dev/null || true
redis-cli shutdown save 2>/dev/null || true
mariadb-admin shutdown 2>/dev/null || true
sleep 1
true
EOF

# scanner contract: the livehelperchat checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Install PHP dependencies via Composer into /src/lhc_web/lib/vendor
RUN composer install --working-dir=/src/lhc_web --no-interaction --no-progress --prefer-dist --optimize-autoloader

# Install the extensions bundled in docker-compose-goserver.yml (lhcphpresque + nodejshelper)
# and configure them for local 127.0.0.1 Redis.
COPY --from=go-builder /opt/NodeJS-Helper/nodejshelper /src/lhc_web/extension/nodejshelper
RUN git clone --depth 1 --branch master https://github.com/LiveHelperChat/lhc-php-resque.git /opt/lhc-php-resque \
    && cp -a /opt/lhc-php-resque/lhcphpresque /src/lhc_web/extension/lhcphpresque \
    && cp /opt/lhc-php-resque/lhcphpresque/doc/resque.php /src/lhc_web/resque.php \
    && rm -rf /opt/lhc-php-resque \
    && cp /src/lhc_web/extension/lhcphpresque/settings/settings.ini.default.php /src/lhc_web/extension/lhcphpresque/settings/settings.ini.php \
    && sed -i "s|'localhost'|'127.0.0.1:6379'|g" /src/lhc_web/extension/lhcphpresque/settings/settings.ini.php \
    && sed -i "s|'https://example.org/lhc_web/index.php'|'http://127.0.0.1'|g" /src/lhc_web/extension/lhcphpresque/settings/settings.ini.php \
    && cp /src/lhc_web/extension/nodejshelper/settings/settings.ini.default.php /src/lhc_web/extension/nodejshelper/settings/settings.ini.php \
    && sed -i "s|'localhost'|'127.0.0.1'|g" /src/lhc_web/extension/nodejshelper/settings/settings.ini.php \
    && sed -i "s|'port' => null|'port' => (!empty(getenv('LHC_NODE_JS_PORT')) \&\& getenv('LHC_NODE_JS_PORT') != 80 \&\& getenv('LHC_NODE_JS_PORT') != 443 ? getenv('LHC_NODE_JS_PORT') : null)|g" /src/lhc_web/extension/nodejshelper/settings/settings.ini.php \
    && sed -i "s|'secure' => erLhcoreClassSystem::\$httpsMode|'secure' => (getenv('LHC_NODE_JS_SECURE') == 1 ? true : false)|g" /src/lhc_web/extension/nodejshelper/settings/settings.ini.php \
    && sed -i "s|'track_visitors' => 1|'track_visitors' => (int)(getenv('LHC_NODEJS_TRACK_VISITORS') ?: 0)|g" /src/lhc_web/extension/nodejshelper/settings/settings.ini.php

# Install Live Helper Chat on MariaDB via the built-in CLI installer and seed a standard
# non-admin operator account for access-control reproductions:
#   admin / admin         Administrators group
#   operator / operator   Operators group (Support department)
RUN <<'EOF'
#!/bin/bash
set -euo pipefail

chown -R www-data:www-data /src/lhc_web/cache /src/lhc_web/settings /src/lhc_web/var
find /src/lhc_web/cache /src/lhc_web/settings /src/lhc_web/var -type d -exec chmod 775 {} +

lhc-start

mariadb -e "CREATE DATABASE lhc CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
            CREATE USER 'lhc'@'%' IDENTIFIED BY 'lhc';
            GRANT ALL PRIVILEGES ON lhc.* TO 'lhc'@'%';
            FLUSH PRIVILEGES;"

cat > /tmp/lhc-install.ini <<'INI'
[db]
host = 127.0.0.1
user = lhc
password = lhc
database = lhc
port = 3306

[admin]
AdminUsername = admin
AdminPassword = admin
AdminEmail = admin@example.com
AdminName = Admin
AdminSurname = User
Domain = 127.0.0.1
DefaultDepartament = Support
ForceVirtualHost = 1
Extensions = lhcphpresque,nodejshelper
ApacheUserGroupName = www-data
ApacheUserName = www-data
TimeZone = UTC
WebhooksEnabled = 1
WebhooksWorker = resque
DefaultConfigs = []
INI

# cli/install-cli.php exits 1 even after completing step4, so verify settings.ini.php directly.
(cd /src/lhc_web && php cli/install-cli.php /tmp/lhc-install.ini || true)
rm -f /tmp/lhc-install.ini

php -r '
$cfg = include "/src/lhc_web/settings/settings.ini.php";
if (empty($cfg["settings"]["site"]["installed"])) {
    fwrite(STDERR, "Live Helper Chat CLI installation did not finish\n");
    exit(1);
}
echo "Installed OK (secrethash length=" . strlen($cfg["settings"]["site"]["secrethash"]) . ")\n";
'

# Seed a non-admin operator account (`operator` / `operator`) in the Operators group.
(cd /src/lhc_web && php -r '
require_once "lib/core/lhcore/password.php";
require_once "ezcomponents/Base/src/base.php";
ezcBase::addClassRepository("./", "./lib/autoloads");
spl_autoload_register(["ezcBase", "autoload"], true, false);
spl_autoload_register(["erLhcoreClassSystem", "autoload"], true, false);
erLhcoreClassSystem::init();
ezcBaseInit::setCallback("ezcInitDatabaseInstance", "erLhcoreClassLazyDatabaseConfiguration");

$user = new erLhcoreClassModelUser();
$user->setPassword("operator");
$user->email = "operator@example.com";
$user->name = "Support";
$user->surname = "Operator";
$user->username = "operator";
$user->all_departments = 0;
$user->departments_ids = "1";
$user->pswd_updated = time();
erLhcoreClassUser::getSession()->save($user);

$groupUser = new erLhcoreClassModelGroupUser();
$groupUser->group_id = 2;
$groupUser->user_id = $user->id;
erLhcoreClassUser::getSession()->save($groupUser);

$db = ezcDbInstance::get();
$stmt = $db->prepare("INSERT INTO lh_userdep (user_id, dep_id, last_activity, hide_online, last_accepted, active_chats, type, dep_group_id, exclude_autoasign) VALUES (:uid, 1, 0, 0, 0, 0, 0, 0, 0)");
$stmt->bindValue(":uid", $user->id, PDO::PARAM_INT);
$stmt->execute();

echo "Created operator user id=" . $user->id . "\n";
')

chown -R www-data:www-data /src/lhc_web/cache /src/lhc_web/settings /src/lhc_web/var
lhc-stop
EOF

# Smoke-test every service in the stack (Nginx, PHP-FPM, MariaDB, Redis, Go WebSocket server, Resque, Cron).
RUN <<'EOF'
#!/bin/bash
set -euo pipefail

lhc-start

# Wait briefly for Resque workers to fork
sleep 2

# 1. Public visitor page and admin login page via Nginx + PHP-FPM + MariaDB + Redis sessions
curl -fsS -o /dev/null -w "GET / -> %{http_code}\n" http://127.0.0.1/
login_html=$(curl -fsS http://127.0.0.1/site_admin/user/login)
echo "$login_html" | grep -qi "password" || { echo "admin login page missing password field" >&2; exit 1; }
echo "GET /site_admin/user/login -> OK"

# 2. Sensitive PHP files must not execute directly or leak source
settings_body=$(curl -sS http://127.0.0.1/settings/settings.ini.php)
if echo "$settings_body" | grep -q "secrethash"; then
    echo "ERROR: settings.ini.php source was exposed!" >&2
    exit 1
fi

# 3. Go WebSocket server (direct health-check + proxied /socketcluster/ via Nginx)
curl -fsS http://127.0.0.1:8000/health-check && echo
sc_code=$(curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1/socketcluster/)
echo "GET /socketcluster/ -> $sc_code"
test "$sc_code" != "502" && test "$sc_code" != "503" && test "$sc_code" != "504"

# 4. PHP-Resque worker and LHC cron entrypoint
pgrep -f 'resque-1\.2:' >/dev/null || { echo "php-resque worker did not start" >&2; exit 1; }
(cd /src/lhc_web && setpriv --reuid=www-data --regid=www-data --init-groups php cron.php -s site_admin -c cron/workflow)

lhc-stop

# Start the scan with clean runtime logs and mailbox.
: > /var/log/nginx/error.log
: > /var/log/php-error.log
: > /var/log/php-fpm-error.log
: > /var/log/lhcnodejs.log
: > /src/lhc_web/cache/resque.log
rm -f /var/mail/lhc/*.eml
EOF

# Keep generated/installed runtime files out of `git status` in /src.
RUN { echo '.oss-scanner/'; \
      echo 'lhc_web/extension/lhcphpresque/'; \
      echo 'lhc_web/extension/nodejshelper/'; \
      echo 'lhc_web/resque.php'; \
      echo 'lhc_web/cache/resque.log'; \
    } >> /src/.git/info/exclude \
    && git status --short

WORKDIR /src
