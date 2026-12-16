# syntax=docker/dockerfile:1
#
# Builds the Xen hypervisor and toolstack, and installs what is needed to boot the hypervisor under QEMU with no
# network. The distribution and the package list follow the container the Xen Project's own CI uses for x86-64
# (automation/build/debian/13-x86_64.dockerfile in the Xen tree).
#
# The image is x86-64 whatever the build host is: the x86-64 hypervisor, the toolstack and XTF are built natively,
# and the Arm hypervisors are cross-compiled from it.
FROM --platform=linux/amd64 debian:trixie
ENV DEBIAN_FRONTEND=noninteractive

RUN <<EOF
#!/bin/bash
    set -eu

    apt-get update

    DEPS=(
        # Xen
        bison
        build-essential
        checkpolicy
        flex
        python3
        # Xen, cross-compiled for arm64 and arm32
        gcc-aarch64-linux-gnu
        gcc-arm-linux-gnueabihf

        # Tools (general)
        ca-certificates
        cpio
        git
        pkg-config
        wget
        # libxenguest dombuilder
        libbz2-dev
        liblz4-dev
        liblzma-dev
        liblzo2-dev
        libzstd-dev
        zlib1g-dev
        # libacpi
        acpica-tools
        # libxl
        uuid-dev
        libnl-3-dev
        libyajl-dev
        # xentop
        libncurses-dev
        # Python bindings
        python3-dev
        python3-setuptools
        # Ocaml bindings/oxenstored
        ocaml
        ocaml-findlib

        # Running Xen, and the firmware hvmloader embeds
        qemu-system-x86
        seabios
    )

    apt-get -y --no-install-recommends install "${DEPS[@]}"

    rm -rf /var/lib/apt/lists/*
EOF

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# The hypervisor, built out of tree, which leaves /src/xen clean for each of the builds.
RUN <<EOF
#!/bin/bash
    set -eu

    # x86-64, release build. This is the configuration that is security supported, so a finding has to hold here.
    make -C xen O=/build/xen-release defconfig
    xen/scripts/config --file /build/xen-release/.config -d DEBUG
    make -C xen O=/build/xen-release olddefconfig
    make -C xen O=/build/xen-release -j"$(nproc)"

    # x86-64, debug build: assertions, frame pointers, the undefined behaviour sanitizer, and the forced emulation
    # prefix (enabled with hvm_fep on the Xen command line). For diagnosing and reproducing only.
    make -C xen O=/build/xen-debug defconfig
    xen/scripts/config --file /build/xen-debug/.config -e DEBUG -e UBSAN
    make -C xen O=/build/xen-debug olddefconfig
    make -C xen O=/build/xen-debug -j"$(nproc)"
EOF

# The Arm hypervisors, cross-compiled, so that changes to xen/arch/arm and to common code can be compile-tested.
# A failure here does not stop the build.
RUN <<EOF
#!/bin/bash
    set -u

    build_arm() {
        local arch=$1 cross=$2

        make -C xen O=/build/xen-$arch XEN_TARGET_ARCH=$arch CROSS_COMPILE=$cross defconfig &&
        make -C xen O=/build/xen-$arch XEN_TARGET_ARCH=$arch CROSS_COMPILE=$cross -j"$(nproc)" ||
        echo "WARNING: the $arch hypervisor did not build"
    }

    build_arm arm64 aarch64-linux-gnu-
    build_arm arm32 arm-linux-gnueabihf-
EOF

# The toolstack (libxl, xl, libxenguest, xenstored, xenconsoled, hvmloader, ...), built in tree and installed
# under /src/dist/install. QEMU and SeaBIOS are separate projects: the distribution's are used, so that the build
# does not clone them, and stub domains and the documentation are left out. Configuring, building and testing are
# separate steps, so that a step that fails can be repeated without the ones before it.
RUN ./configure --prefix=/usr --disable-docs --disable-stubdom \
        --with-system-qemu=/usr/bin/qemu-system-i386 \
        --with-system-seabios=/usr/share/seabios/bios.bin

RUN make -j"$(nproc)" dist-tools

# The unit tests under tools/tests that run without a hypervisor. A failing test must not stop the build.
RUN <<EOF
#!/bin/bash
    set -u

    for t in x86_emulator cpu-policy pdx rangeset vpci domid; do
        make -C tools/tests/$t -j"$(nproc)" run || echo "WARNING: tools/tests/$t reported failures"
    done
EOF

# The Xen Test Framework: small guest kernels, each of which exercises one piece of guest-visible behaviour.
RUN <<EOF
#!/bin/bash
    set -eu

    git clone https://xenbits.xenproject.org/git-http/xtf.git /xtf
    make -C /xtf -j"$(nproc)"
EOF

# Boots Xen under QEMU (emulation only, no KVM) with an XTF test as dom0: QEMU's -kernel loads Xen, and the test
# is passed as the initial ramdisk. A test built for an hvm environment is booted as a PVH dom0.
COPY --chmod=755 <<'EOF' /usr/local/bin/xen-qemu-xtf
#!/bin/bash
#
# xen-qemu-xtf <xen binary> <xtf test binary> [more Xen command line options]
#
# Prints the console, and stops QEMU when the test reports its result or Xen stops. The exit status is 0 if the
# test printed "Test result: SUCCESS". XEN_QEMU_TIMEOUT sets the time limit, in seconds (300 by default).

if [ $# -lt 2 ]; then
    echo "usage: $0 <xen binary> <xtf test binary> [more Xen command line options]" >&2
    exit 2
fi

xen=$1 xtf=$2
shift 2

case "$(basename "$xtf")" in
    test-hvm*) dom0="dom0=pvh dom0-iommu=none" ;;
    *) dom0="dom0=pv" ;;
esac

log=$(mktemp)

qemu-system-x86_64 -no-reboot -nographic -monitor none -serial "file:$log" \
    -m 2048 -smp 2 -kernel "$xen" -initrd "$xtf" \
    -append "loglvl=all guest_loglvl=all noreboot console=com1 $dom0 $*" >/dev/null 2>&1 &
qemu=$!

tail --pid="$qemu" -n +1 -f "$log" &
tail=$!

end=$((SECONDS + ${XEN_QEMU_TIMEOUT:-300}))
while kill -0 "$qemu" 2>/dev/null && [ "$SECONDS" -lt "$end" ]; do
    grep -aqE "Test result:|halting machine|Manual reset required|Reboot in five seconds" "$log" && break
    sleep 1
done

# Let the last lines of the console reach the log before stopping QEMU.
sleep 2
kill "$qemu" 2>/dev/null
wait "$qemu" 2>/dev/null
kill "$tail" 2>/dev/null
wait "$tail" 2>/dev/null

grep -aq "Test result: SUCCESS" "$log"
status=$?
rm -f "$log"
exit $status
EOF

# Boot the debug hypervisor once with the example test, to show that the image can run Xen. A failure here must
# not stop the build.
RUN xen-qemu-xtf /build/xen-debug/xen /xtf/tests/example/test-pv64-example \
    || echo "WARNING: Xen did not boot the XTF example test under QEMU"
