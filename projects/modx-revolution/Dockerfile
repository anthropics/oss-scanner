FROM debian:trixie-slim
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates composer git mariadb-server php-cli php-curl php-gd \
    php-intl php-mbstring php-mysql php-xml php-zip unzip \
    && rm -rf /var/lib/apt/lists/*

COPY . /src
WORKDIR /src
RUN COMPOSER_ALLOW_SUPERUSER=1 composer install --no-interaction --no-progress --prefer-dist --optimize-autoloader

# Use a database-local account and skip the CI script's recursive chmod.
# The checkout already contains core/cache.
RUN service mariadb start \
    && mariadb -e "CREATE USER 'revo'@'127.0.0.1'; GRANT ALL ON revo_test.* TO 'revo'@'127.0.0.1';" \
    && cd _build/test && sed -e 's/^DBUSER=.*/DBUSER=revo/' -e 's/^mkdir /mkdir -p /' -e '/^chmod /d' generateConfigs.sh > /tmp/setup.sh \
    && bash -e /tmp/setup.sh auto \
    && test -s /src/core/config/config.inc.php \
    && service mariadb stop
