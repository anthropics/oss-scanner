# syntax=docker/dockerfile:1
# Envoy for the OSS Scanner.
#
# A cold Bazel build of Envoy does not fit in the 45 minute budget on 16 CPUs, and the scanning
# machine (2 CPUs, no network, no Bazel dependencies) cannot build it either. Instead this image takes the binaries
# that Envoy CI and OSS-Fuzz already built:
#   /opt/envoy/bin/envoy            the release build (-c opt, BoringSSL, tcmalloc) exactly as published in
#                                   envoyproxy/envoy:debug-dev-<sha>, with its split debug info (envoy.dwp) beside it;
#                                   also `envoy` on PATH
#   /opt/envoy/COMMIT               the commit it was built from: HEAD, or its nearest first-parent ancestor that CI
#                                   has published (CI publishes about an hour after a merge)
#   /opt/envoy/fuzz/*               OSS-Fuzz AddressSanitizer + libFuzzer builds of Envoy's fuzz tests, best effort
#   /opt/envoy/fuzz/COMMIT          the commit those were built from (days behind HEAD, more while OSS-Fuzz builds fail)
#   /opt/envoy/harness/             the edge best-practices configuration from the docs, ready to run, best effort
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive \
    PYTHONUTF8=1 \
    LLVM_SYMBOLIZER_PATH=/usr/bin/llvm-symbolizer-18 \
    ASAN_SYMBOLIZER_PATH=/usr/bin/llvm-symbolizer-18

# Clients and tools for writing reproducers offline: curl and nghttp2 (HTTP/1.1, HTTP/2), python3-h2 (raw HTTP/2
# frames), python3-aioquic (HTTP/3 and QUIC), python3-websockets, socat and netcat (raw TCP and UDP), openssl (TLS).
# lldb and llvm-symbolizer give file and line information for Envoy and turn ASan reports into stack traces; gdb 15
# crashes on the DWARF that Envoy's clang emits.
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git python3 python3-yaml python3-h2 python3-aioquic python3-websockets \
      nghttp2-client openssl socat netcat-openbsd lldb-18 llvm-18 file less procps psmisc \
    && rm -rf /var/lib/apt/lists/* \
    && ln -s /usr/bin/lldb-18 /usr/local/bin/lldb \
    && ln -s /usr/bin/llvm-symbolizer-18 /usr/local/bin/llvm-symbolizer

# scanner contract: the checkout lives inside the image, at /src (with its full history and release tags)
COPY . /src
WORKDIR /src
RUN git config --global --add safe.directory '*'

# The release binary for HEAD, or for its nearest first-parent ancestor that CI has published. Envoy squash-merges,
# so the first-parent history of main is every merged change in order. Only the image's last layer, which holds the
# binary and its debug info, is downloaded. Registry HEAD requests do not count against Docker Hub's pull limit.
RUN <<'EOF' python3 -I -
import json, os, subprocess, sys, tarfile, urllib.error, urllib.request

REPOSITORY = "envoyproxy/envoy"
REGISTRY = f"https://registry-1.docker.io/v2/{REPOSITORY}"
ARCH = subprocess.check_output(["dpkg", "--print-architecture"], text=True).strip()
TOKEN = json.load(urllib.request.urlopen(
    f"https://auth.docker.io/token?service=registry.docker.io&scope=repository:{REPOSITORY}:pull", timeout=60))["token"]
INDEX = "application/vnd.oci.image.index.v1+json,application/vnd.docker.distribution.manifest.list.v2+json"


def registry(path, accept="*/*", method="GET"):
    request = urllib.request.Request(
        f"{REGISTRY}/{path}", method=method, headers={"Authorization": f"Bearer {TOKEN}", "Accept": accept})
    return urllib.request.urlopen(request, timeout=300)


def published(sha):
    try:
        registry(f"manifests/debug-dev-{sha}", INDEX, method="HEAD").close()
        return True
    except urllib.error.HTTPError as error:
        if error.code == 404:
            return False
        raise


head = subprocess.check_output(["git", "-C", "/src", "rev-parse", "HEAD"], text=True).strip()
history = subprocess.check_output(["git", "-C", "/src", "rev-list", "--first-parent", "-n", "200", "HEAD"], text=True)
sha = next((sha for sha in history.split() if published(sha)), None)
if sha is None:
    sys.exit(f"none of the 200 first-parent commits up to {head} has envoyproxy/envoy:debug-dev-<sha> published")

index = json.load(registry(f"manifests/debug-dev-{sha}", INDEX))
platform = next(m for m in index["manifests"] if m.get("platform", {}).get("architecture") == ARCH)
manifest = json.load(registry(f"manifests/{platform['digest']}", platform["mediaType"]))
layer = manifest["layers"][-1]
print(f"envoyproxy/envoy:debug-dev-{sha} ({ARCH}): binary layer {layer['digest']}, {layer['size'] >> 20} MiB",
      flush=True)
os.makedirs("/opt/envoy/bin")
with registry(f"blobs/{layer['digest']}") as blob, tarfile.open(fileobj=blob, mode="r|gz") as tar:
    for member in tar:
        name = os.path.basename(member.name)
        if member.isfile() and name in ("envoy", "envoy.dwp"):
            with tar.extractfile(member) as source, open(f"/opt/envoy/bin/{name}", "wb") as target:
                while chunk := source.read(1 << 20):
                    target.write(chunk)
            os.chmod(f"/opt/envoy/bin/{name}", 0o755)
if not os.path.exists("/opt/envoy/bin/envoy"):
    sys.exit(f"the last layer of envoyproxy/envoy:debug-dev-{sha} holds no envoy binary")

version = subprocess.check_output(["/opt/envoy/bin/envoy", "--version"], text=True).strip()
print(version)
if sha not in version:
    sys.exit(f"the binary does not report commit {sha}")
with open("/opt/envoy/COMMIT", "w") as file:
    file.write(sha + "\n")
behind = subprocess.check_output(["git", "-C", "/src", "rev-list", "--count", f"{sha}..{head}"], text=True).strip()
print(f"the release binary is from {sha}; HEAD {head} is {behind} commits ahead of it")
EOF
# On PATH by directory rather than by a symlink, so that debuggers find envoy.dwp beside the binary they run.
ENV PATH=/opt/envoy/bin:$PATH

# The AddressSanitizer fuzzers from the newest OSS-Fuzz build of an ancestor of HEAD. They confirm memory-safety
# findings, which the release binary (tcmalloc, no sanitizer) often survives silently. Best effort: if OSS-Fuzz has no
# usable build, the image is still useful, so this step records why in /opt/envoy/fuzz/MISSING instead of failing.
RUN <<'EOF' python3 -I -
import json, os, platform, re, shutil, subprocess, urllib.request, zipfile

BUCKET = "https://storage.googleapis.com/clusterfuzz-builds"
DEST = "/opt/envoy/fuzz"
os.makedirs(DEST)


def missing(reason):
    print(f"WARNING: no ASan fuzzers in the image: {reason}", flush=True)
    with open(f"{DEST}/MISSING", "w") as file:
        file.write(reason + "\n")


def builds():
    """Yield the OSS-Fuzz ASan build names for Envoy, newest first."""
    year = int(subprocess.check_output(["git", "-C", "/src", "log", "-1", "--format=%cs"], text=True)[:4])
    for year in range(year, year - 2, -1):
        names, token = [], ""
        while True:
            url = f"{BUCKET}?prefix=envoy/envoy-address-{year}&max-keys=1000" + (f"&marker={token}" if token else "")
            listing = urllib.request.urlopen(url, timeout=60).read().decode()
            page = re.findall(r"<Key>(envoy/envoy-address-\d+)\.zip</Key>", listing)
            names += page
            if "<IsTruncated>true</IsTruncated>" not in listing or not page:
                break
            token = page[-1] + ".zip"
        yield from sorted(names, reverse=True)


def ancestor(rev):
    return subprocess.run(["git", "-C", "/src", "merge-base", "--is-ancestor", rev, "HEAD"],
                          stderr=subprocess.DEVNULL).returncode == 0


if platform.machine() != "x86_64":
    missing(f"OSS-Fuzz builds Envoy for x86_64 only, not {platform.machine()}")
else:
    try:
        for checked, name in enumerate(builds()):
            if checked == 60:
                raise LookupError("none of the 60 newest OSS-Fuzz builds is of an ancestor of HEAD")
            srcmap = json.load(urllib.request.urlopen(f"{BUCKET}/{name}.srcmap.json", timeout=60))
            rev = srcmap["/src/envoy"]["rev"]
            if ancestor(rev):
                break
        else:
            raise LookupError("OSS-Fuzz has no Envoy ASan build from the last two years")
        print(f"{name}.zip is of {rev}", flush=True)
        # About 8 GB: resume after a dropped connection, but give up within 25 minutes so that the build as a whole
        # stays inside its 45.
        subprocess.run(["curl", "-fsS", "--retry", "10", "--retry-all-errors", "--retry-max-time", "900",
                        "--max-time", "600", "-C", "-", "-o", "/tmp/fuzz.zip", f"{BUCKET}/{name}.zip"], check=True)
        with zipfile.ZipFile("/tmp/fuzz.zip") as archive:
            for member in archive.infolist():
                path = archive.extract(member, DEST)
                mode = member.external_attr >> 16
                if mode:
                    os.chmod(path, mode & 0o777)
        with open(f"{DEST}/COMMIT", "w") as file:
            file.write(rev + "\n")
        behind = subprocess.check_output(["git", "-C", "/src", "rev-list", "--count", f"{rev}..HEAD"], text=True)
        print(f"ASan fuzzers are from {rev}; HEAD is {behind.strip()} commits ahead of it")
    except Exception as error:
        shutil.rmtree(DEST, ignore_errors=True)
        os.makedirs(DEST)
        missing(f"{type(error).__name__}: {error}")
    finally:
        if os.path.exists("/tmp/fuzz.zip"):
            os.remove("/tmp/fuzz.zip")
EOF

# The edge best-practices configuration from the docs (docs/root/configuration/best_practices/edge.rst), made
# runnable: TLS on port 10443 for example.com with a self-signed certificate, admin on 127.0.0.1:9090, and an
# HTTP/2 (h2c) upstream on 127.0.0.1:8080 that echoes each request back as JSON; edit upstream.py to play a malicious
# upstream. Best effort, like the fuzzers: the release binary is what matters, so a docs change that breaks this leaves
# a note in /opt/envoy/harness/BROKEN instead of failing the build.
COPY <<'EOF' /opt/envoy/harness/upstream.py
"""An HTTP/2 (h2c, prior knowledge) upstream on 127.0.0.1:8080 that answers each request with a JSON echo of it."""
import json
import socket
import threading

import h2.config
import h2.connection
import h2.events


def echo(request):
    """The reply body for a request: its pseudo-headers, headers and body, cut to fit in one DATA frame."""
    headers = dict(request["headers"])
    reply = {"method": headers.get(":method"), "path": headers.get(":path"), "headers": request["headers"],
             "body": request["body"][:4096].decode(errors="replace")}
    return json.dumps(reply).encode()[:16000]


def serve(sock):
    connection = h2.connection.H2Connection(h2.config.H2Configuration(client_side=False, header_encoding="utf-8"))
    connection.initiate_connection()
    sock.sendall(connection.data_to_send())
    requests = {}
    with sock:
        while data := sock.recv(65536):
            for event in connection.receive_data(data):
                if isinstance(event, h2.events.RequestReceived):
                    requests[event.stream_id] = {"headers": event.headers, "body": b""}
                elif isinstance(event, h2.events.DataReceived):
                    requests[event.stream_id]["body"] += event.data
                    connection.acknowledge_received_data(event.flow_controlled_length, event.stream_id)
                elif isinstance(event, h2.events.StreamEnded):
                    reply = echo(requests.pop(event.stream_id))
                    connection.send_headers(event.stream_id, [
                        (":status", "200"), ("content-type", "application/json"), ("content-length", str(len(reply)))])
                    connection.send_data(event.stream_id, reply, end_stream=True)
            sock.sendall(connection.data_to_send())


listener = socket.create_server(("127.0.0.1", 8080), reuse_port=True)
while True:
    threading.Thread(target=serve, args=(listener.accept()[0],), daemon=True).start()
EOF
RUN <<'EOF' bash
set -uo pipefail
cd /opt/envoy/harness
broken() { echo "WARNING: the edge harness does not work: $1" | tee BROKEN; exit 0; }
mkdir -p certs logs
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes -days 3650 -subj /CN=example.com \
  -addext "subjectAltName=DNS:example.com,DNS:www.example.com" \
  -keyout certs/serverkey.pem -out certs/servercert.pem 2> /dev/null || broken "openssl could not make a certificate"
sed -e 's|"certs/|"/opt/envoy/harness/certs/|' -e 's|port_value: 443$|port_value: 10443|' \
  /src/docs/root/configuration/best_practices/_include/edge.yaml > edge.yaml || broken "no edge.yaml in the docs"
envoy --mode validate -c edge.yaml > logs/validate.log 2>&1 || broken "envoy --mode validate failed: $(tail -3 logs/validate.log)"
setsid python3 upstream.py &
setsid envoy -c edge.yaml --concurrency 2 --log-path logs/envoy.log &
for i in $(seq 60); do curl -fs http://127.0.0.1:9090/ready > /dev/null && break; sleep 1; done
for protocol in --http1.1 --http2; do
  curl -fsSk $protocol --resolve example.com:10443:127.0.0.1 https://example.com:10443/smoke | grep -q '"/smoke"' \
    || broken "a $protocol request through Envoy did not reach the upstream"
done
echo "edge harness: HTTP/1.1 and HTTP/2 over TLS reach the upstream through $(envoy --version | grep -o 'version: .*')"
curl -fs -X POST http://127.0.0.1:9090/quitquitquit > /dev/null
pkill -f upstream.py
sleep 2
rm -rf logs/*
EOF
