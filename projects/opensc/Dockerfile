FROM ubuntu:24.04

COPY . /src
WORKDIR /src

RUN apt-get update
RUN apt-get install -y --no-install-recommends sudo autoconf automake libtool pkg-config make gcc libssl-dev

RUN .github/setup-linux.sh
RUN .github/build.sh piv-sm
