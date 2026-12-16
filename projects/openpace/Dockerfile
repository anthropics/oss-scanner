FROM ubuntu:noble

COPY . /src
WORKDIR /src

RUN apt-get update
RUN apt-get install -y --no-install-recommends sudo python3 python3-pip python3-venv autoconf automake libtool pkg-config make gcc libssl-dev

RUN python3 -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
RUN python3 -m pip install --upgrade pip setuptools wheel

RUN .github/build.sh ubuntu
