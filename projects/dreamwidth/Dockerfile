# Dreamwidth, built on the project's own test image (the one CI uses), which
# already has the system packages, CPAN modules, MySQL, Memcached, Node build
# tools and a seeded database.
FROM ghcr.io/dreamwidth/devcontainer:latest

ENV LJHOME=/src \
    PERL5LIB=/opt/dreamwidth-extlib/lib/perl5 \
    DEBIAN_FRONTEND=noninteractive

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Bring CPAN dependencies up to this checkout (a no-op when the image is current).
RUN cpm install --no-color --resolver metadb -L /opt/dreamwidth-extlib/ - < doc/dependencies-cpanm

# Site config and the extlib symlink, as the devcontainer setup does.
RUN mkdir -p ext/local \
    && ln -sfn /src/.devcontainer/config/etc/dw-etc ext/local/etc \
    && ln -sfn /opt/dreamwidth-extlib extlib

# Bring the database up to this checkout's schema, then build CSS and JS.
# MySQL is stopped at the end; start it again with `service mysql start`.
RUN service mysql start \
    && bin/upgrading/update-db.pl -r --innodb \
    && bin/upgrading/update-db.pl -r --cluster=all --innodb \
    && bin/upgrading/update-db.pl -p \
    && bin/upgrading/texttool.pl load \
    && t/bin/initialize-db \
    && bin/build-static.sh \
    && service mysql stop

# Cheap checks so we know the image works; failures don't stop the build.
RUN service mysql start \
    && (prove t/00-compile.t t/cleaner-*.t || echo "WARNING: tests reported failures") \
    ; service mysql stop
