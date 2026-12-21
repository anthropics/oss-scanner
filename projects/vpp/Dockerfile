# oss-scanner build of VPP
FROM ubuntu:26.04

ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends \
    git make curl wget sudo \
    && rm -rf /var/lib/apt/lists/*

# Copy-in temporary build tree vpp git repo
WORKDIR /scratch/vpp
COPY . .

# install build dependencies
RUN make UNATTENDED=yes install-deps \
    && rm -rf /var/lib/apt/lists/*

# install external package dependencies
RUN make UNATTENDED=yes install-ext-deps

# Build and sanity test debug image
RUN make TEST=test_l2*,test_ip4,test_ip6 test-debug

