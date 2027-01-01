# syntax=docker/dockerfile:1
# SPDX-License-Identifier: AGPL-3.0-only
# SPDX-FileCopyrightText: 2026 Univention GmbH
#
# Univention Directory Manager (UDM) REST API with OpenLDAP, Directory Notifier and Listener, and the Apache
# proxy, for the Anthropic OSS Scanner.
# Build context: a checkout of https://github.com/univention/univention-corporate-server, branch 5.2-8:
# the branch of UCS_VERSION.
#
# Start the services with `nubus-services` (`nubus-services restart` after changing /src); `systemctl` and
# `service` call it. Then run the tests:
#   cd /opt/container-udm-rest && pytest tests/integration
#   ucs-test -E dangerous -s udm-rest
#   cd /usr/share/ucs-test/59_udm && pytest -c ../pytest.ini --confcutdir=.. -p ucs_test_oss_scanner -n=4 --dist loadgroup \
#     [0-9]*.py
#   cd /src/management/univention-directory-manager-modules && pytest --doctest-modules --doctest-ignore-import-errors \
#     -o doctest_optionflags="ALLOW_BYTES ALLOW_UNICODE" modules unittests
#   cd /src/management/univention-directory-manager-rest && pytest unittests
# Endpoints: https://ucs.univention-organization.intranet/univention/udm/ (Apache),
# http://127.0.0.1:9979/udm/ (UDM REST API), ldap://127.0.0.1:389/, ldapi:///
# Accounts, all with password `univention`: `cn=admin,dc=univention-organization,dc=intranet`, `Administrator`,
# and the host account `ucs$`.
# /usr/local/share/oss-scanner/linked-sources.txt lists the files of /src that replace the packaged ones.

ARG UCS_VERSION=5.2.8
ARG UCS_BASE_BUILD=20261218
FROM artifacts.software-univention.de/nubus-dev/images/ucs-base:${UCS_VERSION}-build.${UCS_BASE_BUILD}
ARG UCS_VERSION

SHELL ["/bin/bash", "-euo", "pipefail", "-c"]
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8

# The maintainer scripts of UCS packages expect a joined UCS system with systemd and UCR.
# Their commands are replaced by no-ops for the installation, except UCR: reading works, `ucr set` and
# `ucr unset` store values without running handlers, `ucr commit` and `ucr register` are skipped.
# Handlers would also rewrite /etc/hosts and /etc/resolv.conf, which are read-only during a build.
# The UCR stub needs Python, so until univention-config is installed the stubs record UCR calls.
RUN <<'EOF'
stubs=(a2dismod a2dissite a2enconf a2enmod a2ensite call_joinscript create_logfile deb-systemd-invoke invoke-rc.d
       stop_udm_cli_server systemctl umc_frontend_new_hash univention-management-console-acls)
for cmd in "${stubs[@]}"; do
  printf '#!/bin/sh\necho "Faking command: $0 $*" >&2\n' > "/usr/local/bin/${cmd}"
  chmod 755 "/usr/local/bin/${cmd}"
done
for cmd in ucr univention-config-registry; do
  # One call per line, arguments separated by the ASCII unit separator.
  printf '%s\n' '#!/bin/sh' 'for arg; do printf "%s\037" "$arg"; done >> /tmp/ucr-calls' 'echo >> /tmp/ucr-calls' \
    > "/usr/local/bin/${cmd}"
  chmod 755 "/usr/local/bin/${cmd}"
done
printf '#!/bin/sh\nexit 101\n' > /usr/sbin/policy-rc.d
chmod 755 /usr/sbin/policy-rc.d
# The slapd postinst calls its init script directly, ignoring policy-rc.d.
dpkg-divert --local --rename --add /etc/init.d/slapd
ln --symbolic /bin/true /etc/init.d/slapd
echo 'slapd slapd/no_configuration boolean true' | debconf-set-selections

if ! grep --quiet --no-messages --recursive "ucs${UCS_VERSION//./}" /etc/apt/sources.list /etc/apt/sources.list.d/; then
  echo "The package sources of the base image are not those of UCS ${UCS_VERSION}." >&2
  exit 1
fi
apt-get update
apt-get install --assume-yes --no-install-recommends shell-univention-lib univention-config
# Postinst scripts source these for helper functions; the stubs above take their place.
cp -a /usr/share/univention-lib /tmp/univention-lib
for lib in all join umc; do
  echo 'PATH="/usr/local/bin:${PATH}"' > "/usr/share/univention-lib/${lib}.sh"
done
EOF

COPY <<'EOF' /usr/local/bin/ucr
#!/usr/bin/python3
"""UCR during the image build: see the Dockerfile."""
import os
import re
import sys

from univention.config_registry import ConfigRegistry


def apply(calls):
    ucr = ConfigRegistry()
    ucr.load()
    changes = {}
    for args in calls:
        args = [arg for arg in args if not arg.startswith("--")]
        if args[:1] == ["set"]:
            for arg in args[1:]:
                match = re.fullmatch(r"([^=?]+)([=?])(.*)", arg, re.S)
                if not match:
                    sys.exit(f"ucr set: invalid argument: {arg}")
                key, operator, value = match.groups()
                if operator == "=" or changes.get(key, ucr.get(key)) is None:
                    changes[key] = value
        elif args[:1] == ["unset"]:
            changes.update(dict.fromkeys(args[1:]))
    ucr.update(changes)
    ucr.save()


if os.path.exists("/tmp/ucr-calls"):
    with open("/tmp/ucr-calls") as recorded:
        apply(line.rstrip("\n").split("\x1f")[:-1] for line in recorded)
    os.remove("/tmp/ucr-calls")
command = next((arg for arg in sys.argv[1:] if not arg.startswith("-")), "")
if command in ("set", "unset"):
    apply([sys.argv[1:]])
elif command in ("commit", "register", "unregister", "update"):
    print(f"Skipping during the build: ucr {' '.join(sys.argv[1:])}", file=sys.stderr)
elif command:
    os.execv("/usr/sbin/univention-config-registry", ["univention-config-registry", *sys.argv[1:]])
EOF

# Fixed domain and LDAP base, which also are the defaults of the container-udm-rest tests.
# Services connect to 127.0.0.1: the image cannot resolve an FQDN during the build, and libldap
# rejects the certificate for "localhost" when it connects over ::1.
# The maintainer scripts of the next step need the server role and the LDAP base.
RUN <<'EOF'
chmod 755 /usr/local/bin/ucr
cp /usr/local/bin/ucr /usr/local/bin/univention-config-registry
base=dc=univention-organization,dc=intranet
ucr set \
  hostname=ucs \
  domainname=univention-organization.intranet \
  ldap/base="${base}" \
  ldap/hostdn="cn=admin,${base}" \
  ldap/server/name=127.0.0.1 \
  ldap/server/port=389 \
  ldap/master=127.0.0.1 \
  ldap/master/port=389 \
  ldap/server/type=master \
  server/role=domaincontroller_master \
  version/version="${UCS_VERSION%.*}" \
  version/patchlevel="${UCS_VERSION##*.}" \
  version/erratalevel=0 \
  uuid/system=00000000-0000-0000-0000-000000000000 \
  locale="de_DE.UTF-8:UTF-8 en_US.UTF-8:UTF-8" \
  kerberos/realm=UNIVENTION-ORGANIZATION.INTRANET \
  license/base="${base}" \
  uldap/start-tls=0 \
  directory/manager/starttls=0 \
  directory/manager/rest/ldap-connection/user-read/start-tls=0 \
  directory/manager/rest/authorized-groups/domain-admins="cn=Domain Admins,cn=groups,${base}" \
  directory/manager/rest/server/address=127.0.0.1 \
  directory/manager/rest/processes=1 \
  directory/manager/blocklist/enabled=true \
  ldap/k5pwd=false \
  ldap/debug/level=none \
  ldap/saml/service-providers= \
  ldap/database/internal/overlay/dds/default-ttl=7200 \
  ldap/database/internal/overlay/dds/max-ttl=86400 \
  ldap/database/internal/overlay/dds/min-ttl=3600
EOF

RUN <<'EOF'
mkdir --parents /var/www/univention-directory-reports
# The base image ships its own versions of some conffiles, for example journald.conf.
apt-get install --assume-yes --no-install-recommends \
  -o Dpkg::Options::=--force-confdef -o Dpkg::Options::=--force-confold \
  slapd slapd-contrib ldap-utils \
  univention-ldap-server univention-ldap-config univention-ldap-acl-master \
  univention-saml-schema \
  univention-directory-notifier univention-directory-listener \
  univention-directory-manager-rest python3-univention-directory-manager-rest \
  python3-univention-directory-manager-rest-client python3-univention-directory-manager-rest-async-client \
  univention-directory-manager-tools univention-management-console-module-udm univention-directory-reports \
  libsasl2-modules-oauthbearer python3-ldap \
  apache2 univention-apache \
  ucs-test-framework ucs-test-udm-rest ucs-test-udm python3-univention-appcenter python3-prometheus-client \
  locales procps curl git python3-pytest python3-pytest-cov python3-pytest-xdist python3-jsondiff python3-requests
rm -rf /var/lib/apt/lists/*

rm /usr/local/bin/{a2dismod,a2dissite,a2enconf,a2enmod,a2ensite,call_joinscript,create_logfile,deb-systemd-invoke} \
  /usr/local/bin/{invoke-rc.d,stop_udm_cli_server,systemctl,umc_frontend_new_hash} \
  /usr/local/bin/{univention-management-console-acls,ucr,univention-config-registry}
rm /usr/share/univention-lib/{all,join,umc}.sh
cp -a /tmp/univention-lib/. /usr/share/univention-lib/
rm -r /tmp/univention-lib
rm /usr/sbin/policy-rc.d /etc/init.d/slapd
dpkg-divert --local --rename --remove /etc/init.d/slapd

# The REST API starts one worker per language.
localedef -i de_DE -c -f UTF-8 -A /usr/share/locale/locale.alias de_DE.UTF-8
localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8

# Render the templates the image needs; `ucr set` at runtime renders the others.
apache=$(sed -n 's#^\(Multi\)\?[Ff]ile: \(etc/apache2/.*\)#/\2#p' /etc/univention/templates/info/*.info | sort -u)
ucr commit /etc/ldap/slapd.conf /etc/ldap/ldap.conf /etc/krb5.conf /etc/univention/directory/reports/config.ini \
  /etc/default/univention-directory-notifier /etc/default/univention-directory-listener ${apache} >/dev/null
grep -q '^suffix.*"dc=univention-organization,dc=intranet"' /etc/ldap/slapd.conf
grep -q '^overlay.*translog' /etc/ldap/slapd.conf
a2enmod -q proxy_http
a2ensite -q univention-udm
EOF

# Secrets, a server certificate for slapd and Apache, and the initial directory content
# (the steps of the join script 01univention-ldap-server-init.inst that a container needs).
RUN <<'EOF'
for secret in ldap.secret ldap-backup.secret machine.secret; do
  printf univention > "/etc/${secret}"
  chmod 600 "/etc/${secret}"
done

# univention-ssl created the UCS root CA and a certificate for the FQDN. Services connect to 127.0.0.1.
fqdn=ucs.univention-organization.intranet
ssl=/etc/univention/ssl
openssl req -new -key "${ssl}/${fqdn}/private.key" -subj "/CN=${fqdn}" -out /tmp/server.csr
openssl x509 -req -in /tmp/server.csr -days 3650 -CA "${ssl}/ucsCA/CAcert.pem" \
  -CAkey "${ssl}/ucsCA/private/CAkey.pem" -passin "file:${ssl}/password" -CAcreateserial \
  -extfile <(echo "subjectAltName=DNS:${fqdn},DNS:ucs,DNS:localhost,IP:127.0.0.1") \
  -out "${ssl}/${fqdn}/cert.pem" 2>/dev/null
rm /tmp/server.csr

eval "$(ucr shell ldap/base domainname)"
pw_crypt="$(mkpasswd --hash=sha-512 --stdin < /etc/ldap.secret)"
firstdc="$(sed -e 's|,.*||;s|.*=||' <<< "${ldap_base}")"
sambadomain="${domainname%%.*}"
realm="${domainname^^}"
sid="$(/usr/sbin/univention-newsid)"
mkdir --parents /var/lib/univention-ldap/ldap /var/run/slapd /var/log/univention
cat /usr/share/univention-ldap/base.ldif /usr/share/univention-ldap/core-edition.ldif \
  | sed -e "s|@@%%@@ldap\.pw@@%%@@|${pw_crypt}|;s|@@%%@@backup\.pw@@%%@@|${pw_crypt}|" \
        -e "s|@@%%@@sambadomain@@%%@@|${sambadomain}|;s|@@%%@@firstdc@@%%@@|${firstdc}|" \
        -e "s|@@%%@@realm@@%%@@|${realm}|;s|@@%%@@sid@@%%@@|${sid}|;s|@@%@@domain@@%@@|${domainname}|" \
  | ucr filter \
  | slapadd -f /etc/ldap/slapd.conf
/usr/share/univention-ldap/setup-translog init
/usr/share/univention-ldap/setup-internal init
EOF

# The image has no systemd. nubus-services starts and stops the services; systemctl and service call it.
COPY <<'EOF' /usr/local/bin/nubus-services
#!/usr/bin/python3
"""
Usage: nubus-services [start|stop|restart|status] [UNIT...]

Starts, stops or restarts the services of this image, in place of systemd.
Without UNIT: all of them, in the order of UNITS. start does nothing for a unit that already runs.
Except slapd, a unit runs as its systemd unit file and drop-ins (/etc/systemd/system/UNIT.service.d/*.conf)
describe it: Environment, EnvironmentFile, ExecStartPre, ExecStart, ExecStop, Type, StandardOutput.
Logs are in /var/log/univention/.
start also adds the FQDN to /etc/hosts, which is read-only during an image build.
"""

import glob
import os
import re
import resource
import shlex
import signal
import socket
import subprocess
import sys
import time
import urllib.error
import urllib.request
from pathlib import Path

UNITS = (
    "slapd",
    "univention-directory-notifier",
    "univention-directory-listener",
    "univention-directory-manager-rest",
    "apache2",
)
LOGS = Path("/var/log/univention")
PIDS = Path("/run/nubus-services")
SLAPD_URLS = "ldapi:/// ldap://127.0.0.1:389/ ldaps://127.0.0.1:636/"
FQDN = "ucs.univention-organization.intranet"


def add_hosts_entry():
    hosts = Path("/etc/hosts")
    try:
        if not re.search(rf"\s{re.escape(FQDN)}(\s|$)", hosts.read_text()):
            with hosts.open("a") as out:
                out.write(f"127.0.0.1\t{FQDN} ucs\n")
    except OSError:
        pass


def port_open(port):
    with socket.socket() as sock:
        sock.settimeout(1)
        return sock.connect_ex(("127.0.0.1", port)) == 0


def udm_rest_ready(env):
    url = "http://127.0.0.1:9979%s/udm/" % env.get("UDM_REST_API_ROOT_PATH", "")
    try:
        urllib.request.urlopen(url, timeout=2)
    except urllib.error.HTTPError as exc:
        return exc.code in (401, 406)
    except OSError:
        return False
    return True


READY = {
    "slapd": lambda env: subprocess.run(
        ["ldapsearch", "-x", "-H", "ldapi:///", "-b", "", "-s", "base"], capture_output=True).returncode == 0,
    "univention-directory-notifier": lambda env: port_open(6669),
    "univention-directory-listener": lambda env: pid_of("univention-directory-listener") is not None,
    "univention-directory-manager-rest": udm_rest_ready,
    "apache2": lambda env: port_open(80),
}


def unit_config(unit):
    config = {"Type": "simple", "Environment": [], "EnvironmentFile": [], "ExecStartPre": [], "ExecStart": [],
              "ExecStop": [], "StandardOutput": ""}
    files = [f"/lib/systemd/system/{unit}.service", *sorted(glob.glob(f"/etc/systemd/system/{unit}.service.d/*.conf"))]
    for path in filter(os.path.exists, files):
        section = None
        for line in Path(path).read_text().splitlines():
            line = line.strip()
            if not line or line[0] in "#;":
                continue
            if line.startswith("["):
                section = line
                continue
            key, _, value = line.partition("=")
            if section != "[Service]" or key not in config:
                continue
            if isinstance(config[key], list):
                config[key] = config[key] + [value] if value else []
            else:
                config[key] = value
    return config


def unit_environment(config):
    env = dict(os.environ)
    for path in config["EnvironmentFile"]:
        optional = path.startswith("-")
        path = path.lstrip("-")
        if optional and not os.path.exists(path):
            continue
        for line in Path(path).read_text().splitlines():
            for assignment in shlex.split(line, comments=True):
                key, _, value = assignment.partition("=")
                env[key] = value
    for line in config["Environment"]:
        for assignment in shlex.split(line):
            key, _, value = assignment.partition("=")
            env[key] = value
    return env


def command(line, env):
    """Split an Exec line like systemd: $VAR becomes several words, ${VAR} one."""
    argv = []
    for word in shlex.split(line.lstrip("-@+!:")):
        whole = re.fullmatch(r"\$(\w+)", word)
        if whole:
            argv += env.get(whole.group(1), "").split()
        else:
            argv.append(re.sub(r"\$\{(\w+)\}", lambda m: env.get(m.group(1), ""), word))
    return argv


def processes():
    """(pid, process group) of all processes, without zombies: PID 1 of a container may not reap them."""
    for stat in glob.glob("/proc/[0-9]*/stat"):
        try:
            fields = Path(stat).read_text().rpartition(")")[2].split()
        except OSError:
            continue
        if fields[0] != "Z":
            yield int(stat.split("/")[2]), int(fields[2])


def pid_of(unit):
    path = PIDS / unit
    try:
        pid = int(path.read_text())
    except (OSError, ValueError):
        return None
    if any(group == pid for _, group in processes()):
        return pid
    path.unlink(missing_ok=True)
    return None


def wait(condition, what, log, seconds=120):
    for _ in range(seconds * 2):
        if condition():
            return
        time.sleep(0.5)
    tail = subprocess.run(["tail", "-n", "20", str(log)], capture_output=True, text=True).stdout
    sys.exit(f"{what} (see {log}):\n{tail}")


def start(unit):
    PIDS.mkdir(parents=True, exist_ok=True)
    LOGS.mkdir(parents=True, exist_ok=True)
    if unit == "slapd":
        config, env, log = {"Type": "simple"}, dict(os.environ), LOGS / "slapd.log"
    else:
        config = unit_config(unit)
        env = unit_environment(config)
        log = Path(config["StandardOutput"].removeprefix("append:") or LOGS / f"{unit}.log")
    if READY[unit](env) and (config["Type"] == "forking" or pid_of(unit)):
        return
    with open(log, "ab") as out:
        options = {"env": env, "stdout": out, "stderr": out, "stdin": subprocess.DEVNULL, "cwd": "/"}
        if unit == "slapd":
            # Render slapd.conf from the templates in /src, so that changes to ACLs and schemas take effect.
            subprocess.run(["ucr", "commit", "/etc/ldap/slapd.conf"], check=True, stdout=subprocess.DEVNULL)
            os.makedirs("/var/run/slapd", exist_ok=True)
            # slapd allocates memory per possible file descriptor; container defaults can be ~10^9.
            limit = lambda: resource.setrlimit(resource.RLIMIT_NOFILE, (4096, 4096))  # noqa: E731
            argv = ["slapd", "-f", "/etc/ldap/slapd.conf", "-h", SLAPD_URLS, "-d", "0"]
            process = subprocess.Popen(argv, preexec_fn=limit, start_new_session=True, **options)
            (PIDS / unit).write_text(str(process.pid))
        else:
            for line in config["ExecStartPre"]:
                subprocess.run(command(line, env), check=not line.startswith("-"), **options)
            for line in config["ExecStart"]:
                if config["Type"] == "forking":
                    subprocess.run(command(line, env), check=True, **options)
                else:
                    process = subprocess.Popen(command(line, env), start_new_session=True, **options)
                    (PIDS / unit).write_text(str(process.pid))
    wait(lambda: READY[unit](env), f"{unit} did not start", log)
    if unit != "slapd" and config["Type"] != "forking":
        time.sleep(1)
        if not pid_of(unit):
            wait(lambda: False, f"{unit} exited", log, seconds=0)


def stop(unit):
    if unit != "slapd":
        config = unit_config(unit)
        if config["Type"] == "forking":
            env = unit_environment(config)
            for line in config["ExecStop"]:
                subprocess.run(command(line, env), stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
            wait(lambda: not READY[unit](env), f"{unit} did not stop", LOGS / f"{unit}.log", seconds=30)
            return
    pid = pid_of(unit)
    if pid is None:
        return
    # SIGINT makes slapd flush the databases, some of which run with nosync.
    os.killpg(pid, signal.SIGINT if unit == "slapd" else signal.SIGTERM)
    for _ in range(60):
        if pid_of(unit) is None:
            return
        time.sleep(0.5)
    os.killpg(pid, signal.SIGKILL)


def main(argv):
    action = argv[0] if argv else "start"
    units = [unit.removesuffix(".service") for unit in argv[1:]] or list(UNITS)
    unknown = [unit for unit in units if unit not in UNITS]
    if action not in ("start", "stop", "restart", "status") or unknown:
        print(__doc__, file=sys.stderr)
        sys.exit(f"Unknown {'units: ' + ' '.join(unknown) if unknown else 'action: ' + action}")
    units.sort(key=UNITS.index)
    if action == "status":
        inactive = [unit for unit in units if not READY[unit](os.environ)]
        for unit in units:
            print(f"{unit}: {'inactive' if unit in inactive else 'active'}")
        sys.exit(3 if inactive else 0)
    if action in ("stop", "restart"):
        for unit in reversed(units):
            stop(unit)
    if action in ("start", "restart"):
        add_hosts_entry()
        for unit in units:
            start(unit)
        print("Running:", ", ".join(units))


main(sys.argv[1:])
EOF

COPY <<'EOF' /usr/local/sbin/systemctl-stand-in
#!/bin/bash
# systemctl in place of systemd: hands the units of nubus-services to it, and ignores everything else.
action="" units=()
for arg; do
  case "${arg}" in
    -*) ;;
    *) if [ -z "${action}" ]; then action="${arg}"; else units+=("${arg%.service}"); fi ;;
  esac
done
known=" $(sed -n '/^UNITS = (/,/^)/s/^ *"\(.*\)",$/\1/p' /usr/local/bin/nubus-services | tr '\n' ' ')"
ours=() others=()
for unit in "${units[@]}"; do
  if [[ "${known}" == *" ${unit} "* ]]; then ours+=("${unit}"); else others+=("${unit}"); fi
done
[ ${#others[@]} -eq 0 ] || echo "systemctl stand-in: no such service in this image: ${others[*]}" >&2
case "${action}" in
  start|stop|restart|status) [ ${#ours[@]} -eq 0 ] || exec nubus-services "${action}" "${ours[@]}" ;;
  reload|try-restart|reload-or-restart|try-reload-or-restart|force-reload)
    [ ${#ours[@]} -eq 0 ] || exec nubus-services restart "${ours[@]}" ;;
  is-active) [ ${#ours[@]} -gt 0 ] && [ ${#others[@]} -eq 0 ] && exec nubus-services status "${ours[@]}" >/dev/null
    exit 3 ;;
  *) echo "systemctl stand-in: ignoring: systemctl $*" >&2 ;;
esac
EOF

COPY <<'EOF' /usr/local/sbin/service-stand-in
#!/bin/sh
# service in place of systemd: service NAME ACTION
exec systemctl "$2" "$1"
EOF

COPY <<'EOF' /usr/local/sbin/init-stand-in
#!/bin/sh
# /etc/init.d/NAME in place of an init script: the listener module ldap_extension restarts slapd with it.
case "$1" in
  crestart|graceful-restart) action=restart ;;
  force-stop|graceful-stop) action=stop ;;
  *) action="$1" ;;
esac
exec systemctl "${action}" "$(basename "$0")"
EOF

# univention_policy_result is built with AddressSanitizer (ASan). GCC 12's ASan crashes at random at process
# start on kernels with vm.mmap_rnd_bits=32 (about one start in four), and then writes
# "AddressSanitizer:DEADLYSIGNAL" without end, which UDM reads into memory. Without address randomization
# (setarch -R) it wouldn't crash, but Docker's seccomp profile forbids that.
COPY <<'EOF' /usr/local/sbin/policy-result-retry
#!/bin/bash
# univention_policy_result in place of the ASan build, which it runs again when ASan crashes at start.
out=$(mktemp) err=$(mktemp)
trap 'rm -f "${out}" "${err}"' EXIT
for _ in 1 2 3 4 5 6 7 8 9 10; do
  # A crashed attempt writes "AddressSanitizer:DEADLYSIGNAL" without end: head stops it with SIGPIPE.
  timeout --signal=KILL 60 /usr/bin/univention_policy_result.asan "$@" 2>&1 > "${out}" | head --bytes=4096 > "${err}"
  rc=${PIPESTATUS[0]}
  grep --quiet '^AddressSanitizer:DEADLYSIGNAL' "${err}" || break
done
cat "${out}"
cat "${err}" >&2
exit "${rc}"
EOF

RUN <<'EOF'
chmod 755 /usr/local/bin/nubus-services /usr/local/sbin/{systemctl,service,init}-stand-in \
  /usr/local/sbin/policy-result-retry
dpkg-divert --local --rename --divert /usr/bin/univention_policy_result.asan --add /usr/bin/univention_policy_result
ln --symbolic /usr/local/sbin/policy-result-retry /usr/bin/univention_policy_result
dpkg-divert --local --rename --add /usr/bin/systemctl
dpkg-divert --local --rename --add /usr/sbin/service
dpkg-divert --local --rename --add /etc/init.d/slapd
ln --symbolic /usr/local/sbin/systemctl-stand-in /usr/bin/systemctl
ln --symbolic /usr/local/sbin/service-stand-in /usr/sbin/service
ln --symbolic /usr/local/sbin/init-stand-in /etc/init.d/slapd
EOF

# Integration tests of the Nubus UDM REST API container image.
ARG CONTAINER_UDM_REST_REF=37a6e524508764a07babfdcd64f4114c70f066af
RUN <<EOF
git init --quiet /opt/container-udm-rest
cd /opt/container-udm-rest
git fetch --quiet --depth 1 https://github.com/univention/container-udm-rest.git "${CONTAINER_UDM_REST_REF}"
git checkout --quiet FETCH_HEAD
EOF

# The ucs-test 01_openapi_validation installs these with pip; the scan runs offline.
RUN python3 -m pip download --quiet --dest /opt/wheelhouse pip "typing-extensions<4.6" openapi-spec-validator \
    && printf '[global]\nno-index = true\nfind-links = /opt/wheelhouse\n' > /etc/pip.conf

COPY <<'EOF' /usr/local/lib/python3.11/dist-packages/ucs_test_oss_scanner.py
"""
pytest plugin for the UCS tests in this image: pytest -p ucs_test_oss_scanner -n=4 --dist loadgroup

The test library waits for the Directory Listener after each change and restarts the UDM CLI server
after each test. With several workers, a test then waits for the changes of all others, and loses its
CLI server when another test ends. The selected tests need neither: UDM reads from the slapd it writes to.
DESELECT lists the tests that need services this image doesn't have or that change UDM modules for all.
Each file runs in one worker. Files in the same GROUPS create objects with the same fixed names, so they
run one after another in the same worker.
"""

import random

import pytest
import univention.testing.udm
import univention.testing.utils

DESELECT = (
    # UMC server
    "80_test_ou_specific_default_groups.py::test_umc_properties_and_user_create",
    "80_test_ou_specific_default_groups.py::test_umc_properties_and_user_create_with_ucs_default",
    # listener module of univention-ssl
    "66_test_udm_computers.py::Test_UCSServerRoles::test_move_computer_ssl",
    # LDAP users and groups in NSS
    "62_test_udm_groups.py::test_indirect_group_user_memberships_file_access",
    # creates an extended attribute
    "71_test_udm_settings_usertemplate.py::test_usertemplate_filter",
    # expects the next free group ID, which tests in other workers take
    "62_test_udm_groups.py::test_group_univention_last_used_value",
)
GROUPS = {
    "12_create_existing_object_does_not_policy_reference.py": "network 10.20.30.0/24",
    "65_test_udm_dhcp.py": "network 10.20.30.0/24",
    "66_test_udm_computers.py": "network 10.20.30.0/24",
    "67_test_udm_dns.py": "network 10.20.30.0/24",
    "70_test_udm_net.py": "network 10.20.30.0/24",
    "13_remove_values_from_ucr_policy.py": "cn=test",
    "14_remove_values_from_share_sambaCustomSettings.py": "cn=test",
}


def _skip(*args, **kwargs):
    pass


for _name in (
    "wait_for",
    "wait_for_listener_replication",
    "wait_for_listener_replication_and_postrun",
    "wait_for_replication",
    "wait_for_replication_and_postrun",
    "wait_for_s4connector_replication",
    "wait_for_connector_replication",
    "wait_for_drs_replication",
):
    setattr(univention.testing.utils, _name, _skip)
univention.testing.udm.UCSTestUDM.stop_cli_server = _skip


@pytest.hookimpl(tryfirst=True)
def pytest_collection(session):
    # pytest-xdist requires the same test IDs in all workers, and some parameters are random.
    random.seed(0)


@pytest.hookimpl(tryfirst=True)  # before pytest-xdist reads the groups
def pytest_collection_modifyitems(config, items):
    random.seed()
    for item in items:
        item.add_marker(pytest.mark.xdist_group(GROUPS.get(item.path.name, item.path.name)))
    selected, deselected = [], []
    for item in items:
        name = item.nodeid.split("[")[0]
        (deselected if any(name.endswith(test) for test in DESELECT) else selected).append(item)
    if deselected:
        config.hook.pytest_deselected(items=deselected)
        items[:] = selected
EOF

# scanner contract: the checkout lives inside the image, at /src
COPY . /src
WORKDIR /src

# Replace installed files of the UCS packages with links to their sources in /src, so that the services
# run the scanned code: Python modules, listener modules, UCR templates (among them slapd.conf with the
# LDAP ACLs), LDAP schemas and LDIFs. A file is linked when exactly one file in /src maps to it.
COPY <<'EOF' /usr/local/sbin/link-src
#!/usr/bin/python3
import collections
import pathlib
import sys

SRC = pathlib.Path("/src")
PY = pathlib.Path("/usr/lib/python3/dist-packages/univention")
TEMPLATES = pathlib.Path("/etc/univention/templates/files")
LDAP = pathlib.Path("/usr/share/univention-ldap")
LISTENER = pathlib.Path("/usr/lib/univention-directory-listener/system")
SKIP = {"test", "doc", ".git"}
# Python source directories installed below univention/ without a univention/ folder of their own.
PY_MAPPED = {
    "base/univention-lib/python": "lib",
    "base/univention-policy/python-lib": "lib",
    "base/univention-python/modules": "",
    "management/univention-directory-manager-modules/python-lib": "lib",
    "management/univention-management-console-module-udm/umc/python/udm": "management/console/modules/udm",
    "services/univention-admin-diary/python/admindiary": "admindiary",
}

candidates = collections.defaultdict(list)
for src in SRC.rglob("*.py"):
    parts = src.relative_to(SRC).parts
    if parts[0] not in SKIP and "univention" in parts[:-1]:
        i = len(parts) - 1 - parts[::-1].index("univention", 1)
        candidates[PY.joinpath(*parts[i + 1:])].append(src)
for directory, target in PY_MAPPED.items():
    for src in (SRC / directory).rglob("*.py"):
        candidates[PY / target / src.relative_to(SRC / directory)].append(src)
for conffiles in SRC.glob("*/*/conffiles"):
    for src in conffiles.rglob("*"):
        if src.is_file():
            candidates[TEMPLATES / src.relative_to(conffiles)].append(src)
for src in SRC.glob("*/*/listener/*.py"):
    candidates[LISTENER / src.name].append(src)
ldap_src = SRC / "management/univention-ldap"
for src in [*ldap_src.glob("*.ldif"), *ldap_src.glob("acl/*")]:
    candidates[LDAP / src.name].append(src)
for src in (ldap_src / "schema").iterdir():
    candidates[LDAP / "schema" / src.name].append(src)

linked, ambiguous = [], []
for installed, sources in sorted(candidates.items()):
    if not installed.is_file() or installed.is_symlink():
        continue
    if len(sources) == 1:
        installed.unlink()
        installed.symlink_to(sources[0])
        linked.append(f"{installed} -> {sources[0]}")
    else:
        ambiguous.append(f"{installed}: {' '.join(map(str, sources))}")

out = pathlib.Path("/usr/local/share/oss-scanner")
out.mkdir(parents=True, exist_ok=True)
(out / "linked-sources.txt").write_text("\n".join(linked) + "\n")
(out / "ambiguous-sources.txt").write_text("\n".join(ambiguous) + "\n")
print(f"linked {len(linked)} files, {len(ambiguous)} ambiguous")
for required in (PY / "admin/rest/module.py", TEMPLATES / "etc/ldap/slapd.conf.d/60univention-ldap-server_acl-master"):
    if not required.is_symlink():
        sys.exit(f"{required} was not linked: did the layout of /src change?")
EOF
RUN <<'EOF'
chmod 755 /usr/local/sbin/link-src
link-src
# The UCS tests of UDM and the UDM REST API, from /src instead of the ucs-test-udm* packages.
# Linking the directory would make pytest load the conftest.py of /src/test/ucs-test/tests as well.
tests=/src/test/ucs-test/tests
rm /usr/share/ucs-test/{59_udm,73_udm-rest}/*
ln --symbolic "${tests}/73_udm-rest"/* /usr/share/ucs-test/73_udm-rest/
# It clones a repository from GitHub, and the scan runs offline.
rm /usr/share/ucs-test/73_udm-rest/04_python_udm_api_client_compatibility
# Of 59_udm only the tests that run in parallel: no restarts of services, no changes to UDM modules (as
# extended attributes do), no shell scripts, no performance tests, nothing that needs services this image
# doesn't have (Samba, DNS server, UMC). The syntax classes are also tested by the doctests in syntax.py.
udm_tests=(
  10_multi-valued-rdn.py 11_policy_reference_after_object_change.py
  12_create_existing_object_does_not_policy_reference.py 13_remove_values_from_ucr_policy.py
  14_remove_values_from_share_sambaCustomSettings.py 57_obj_by_dn.py 59_udm_api_sizelimit.py
  61_test_udm_users_binary_property.py 61_test_udm_users_contact.py 61_test_udm_users_invalid_ldap_users_robust.py
  61_test_udm_users_modification_set_deactivation_and_locked.py 61_test_udm_users_password_expire_date.py
  61_test_udm_users_unique_name_in_container.py 62_test_udm_groups.py 62_test_udm_groups_ad_grouptype.py
  62_test_udm_groups_membership_modlist.py 63_test_udm_containers.py 63_test_udm_containers_with_special_chars.py
  64_test_udm_shares.py 65_test_udm_dhcp.py 66_test_udm_computers.py 67_test_udm_dns.py
  70_test_udm_net.py 71_test_udm_settings_usertemplate.py 72_hook_traceback.py 74_test_udm_blocklists.py
  77_test_roles.py 79_test_udm_univention_sync_memberuid.py 80_test_ou_specific_default_groups.py
)
ln --symbolic "${udm_tests[@]/#/${tests}/59_udm/}" /usr/share/ucs-test/59_udm/
find "${tests}/59_udm" -maxdepth 1 -type f ! -name '[0-9][0-9]_*' \
  -exec ln --symbolic --target-directory=/usr/share/ucs-test/59_udm {} +
EOF

# Default objects that the join scripts create on UCS and the stack-data job in Kubernetes.
# base.ldif already created the containers and default groups.
# Starting the listener here builds its cache, so that it starts quickly in a scan.
RUN <<'EOF'
# Join scripts and the notifier run only on a joined system.
mkdir --parents /var/univention-join
touch /var/univention-join/joined /var/univention-join/status
nubus-services start slapd univention-directory-notifier univention-directory-listener univention-directory-manager-rest
base=dc=univention-organization,dc=intranet
/usr/lib/univention-install/18python-univention-directory-manager.inst
udm users/user create --position "cn=users,${base}" \
  --set username=Administrator --set lastname=Administrator --set firstname=Admin --set password=univention \
  --set sambaRID=500 --set unixhome=/home/Administrator --set primaryGroup="cn=Domain Admins,cn=groups,${base}"
for group in "Domain Users" "DC Backup Hosts"; do
  udm groups/group modify --dn "cn=${group},cn=groups,${base}" --append users="uid=Administrator,cn=users,${base}"
done
domain=univention-organization.intranet
udm dns/forward_zone create --position "cn=dns,${base}" --set zone="${domain}" --set nameserver="ucs.${domain}."
# The host account of the Primary Directory Node. The listener and the REST API use it, as on UCS.
udm computers/domaincontroller_master create --position "cn=dc,cn=computers,${base}" \
  --set name=ucs --set domain="${domain}" --set password=univention \
  --set ip=127.0.0.1 --set dnsEntryZoneForward="zoneName=${domain},cn=dns,${base} 127.0.0.1"
ucr set ldap/hostdn="cn=ucs,cn=dc,cn=computers,${base}"
license_uuid=$(ldapsearch -LLL -x -H ldapi:/// -D "cn=admin,${base}" -y /etc/ldap.secret -b "${base}" \
  '(&(objectClass=univentionLicense)(univentionLicenseModule=admin))' entryUUID | sed -n 's/^entryUUID: //p')
ucr set uuid/license="${license_uuid}"
nubus-services restart univention-directory-listener
/usr/lib/univention-install/22univention-directory-manager-rest.inst

# The UDM modules portals/*, registered like the join script 33univention-portal.inst does, from /src.
portal=/src/management/univention-portal
version=$(sed -n '1s/.*(\(.*\)).*/\1/p' "${portal}/debian/changelog")
extension=(--packagename univention-portal --packageversion "${version}" --ucsversionstart 5.0-7 --ucsversionend 5.99-0)
set +u  # for ldap.sh
. /usr/share/univention-lib/ldap.sh
ucs_registerLDAPExtension "${extension[@]}" --schema "${portal}/udm/schema/univention-portal.schema" \
  --acl "${portal}/udm/acls/62univention-portal.acl" --udm_syntax "${portal}/udm/syntax/univention-portal.py"
for module in portal category entry folder announcement all; do
  ucs_registerLDAPExtension "${extension[@]}" --udm_module "${portal}/udm/handlers/${module}.py"
done
set -u
udm container/cn create --position "cn=univention,${base}" --set name=portals
for name in portal category entry folder config announcement; do
  udm container/cn create --position "cn=portals,cn=univention,${base}" --set name="${name}"
done

for _ in $(seq 120); do
  /usr/lib/nagios/plugins/check_univention_replication -c 1 && break
  sleep 1
done
nubus-services stop
# The udm command's daemon: a stale PID file in /tmp makes later calls wait for it in vain.
. /usr/share/univention-lib/base.sh
stop_udm_cli_server
rm -rf /tmp/admincli_* /tmp/pymp-*
EOF

# A smoke test so the image is known to work; failures do not abort the build.
# Some doctests of the UDM syntax classes need slapd. pyproject.toml limits pytest to unittests/: the options
# for the doctests are those of setup.cfg.
RUN <<'EOF'
nubus-services
cd /opt/container-udm-rest
python3 -m pytest -p no:cacheprovider tests/integration/test_users_user.py || echo "WARNING: pytest reported failures"
cd /src/management/univention-directory-manager-modules
python3 -m pytest -p no:cacheprovider -q --doctest-modules --doctest-ignore-import-errors \
  -o doctest_optionflags="ALLOW_BYTES ALLOW_UNICODE" modules unittests || echo "WARNING: pytest reported failures"
cd /src/management/univention-directory-manager-rest
python3 -m pytest -p no:cacheprovider -q unittests || echo "WARNING: pytest reported failures"
nubus-services stop
rm -rf /tmp/pymp-*
EOF
