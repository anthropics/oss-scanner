# Threat model: Univention Directory Manager REST API

## Products and deployments

Univention Nubus is an identity and access management (IAM) solution.
Nubus is fully open source.
It is the core of three products,
all of which use the UDM REST API:

* Nubus for Kubernetes: Nubus as containers in a Kubernetes cluster.
* Univention Corporate Server (UCS):
  Nubus on a virtual machine or server with UCS,
  the Debian-based server operating system of Univention.
* UCS@school: identity management for schools, built on UCS.

The biggest deployments of Nubus
are operated by German government agencies and state ministries.
UCS@school deployments manage sensitive pupil data.

## What this project does and where untrusted input enters

The Univention Directory Manager (UDM) REST API is the HTTP interface
for managing identities in Univention Nubus and Univention Corporate Server (UCS):
users, groups, computers, containers, policies, and settings,
all stored in OpenLDAP.
It translates HTTP requests into UDM operations,
and UDM translates those into LDAP operations,
validating every property with its syntax classes.

In production a reverse proxy sits in front of the API:
Apache on UCS
(`management/univention-directory-manager-rest/conffiles/etc/apache2/sites-available/univention-udm.conf`,
a plain `ProxyPass /univention/udm/ http://127.0.0.1:9979/udm/`),
an ingress controller in Kubernetes.
The API reads the client address from the last `X-Forwarded-For` entry
and builds links from `X-Forwarded-Host` and `X-Forwarded-Proto`.
Forged `X-Forwarded-*` headers sent directly to port 9979
are not a finding by themselves.
A finding where such a header changes a security decision is.

Untrusted input enters through:

* HTTP requests to `/udm/`:
  path, query parameters (search filters, `query[...]`, paging),
  JSON and form bodies,
  `Accept`, `Accept-Language`, `If-Match` and the other conditional headers.
* The `Authorization` header:
  HTTP Basic, and Bearer tokens passed to LDAP as SASL OAUTHBEARER.
* Data already in LDAP that a less privileged user could write,
  for example their own attributes, rendered back to administrators,
  in the HTML interface, in reports, or in search results.

## Roles and trust, from least to most trusted

1. Anonymous network clients.
2. Authenticated LDAP users who aren't in an authorized group.
   They must get HTTP 403 and nothing else.
3. Users in an authorized group (`directory/manager/rest/authorized-groups/*`)
   with delegated administration
   (`management/univention-directory-manager-modules/modules/univention/admin/authorization/`)
   restricting them to part of the directory or to some object types.
4. Members of `Domain Admins`, and `cn=admin`: fully trusted.

Each request binds to LDAP with the caller's credentials,
so the LDAP ACLs
(`management/univention-ldap/conffiles/etc/ldap/slapd.conf.d/6*_acl-*`, `70*`)
are a second boundary below the UDM authorization code.

## Components in scope

The scanner should search only these directories of the UCS repository.
They are the sources of the code that runs in the image;
`/usr/local/share/oss-scanner/linked-sources.txt` in the image
lists every installed file that is a link into `/src`.

Most important:

* `management/univention-directory-manager-rest/`:
  the REST API itself (`src/univention/admin/rest/`).
* `management/univention-directory-manager-modules/`:
  the UDM library,
  with the object handlers (`modules/univention/admin/handlers/`),
  property syntax validation (`modules/univention/admin/syntax.py`),
  LDAP mapping and filter handling,
  and delegated administration (`modules/univention/admin/authorization/`).
* `management/univention-ldap/`:
  the OpenLDAP configuration templates with the ACLs (`conffiles/etc/ldap/`),
  the schemas (`schema/`)
  and the initial directory content
  (`base.ldif`, `core-edition.ldif`, `internal.ldif`).

Also in scope, used by the above:

* `management/univention-management-console/` (`src/univention/management/console/`)
  and `management/univention-management-console-module-udm/` (`umc/python/udm/`).
* `management/univention-authorization/`
* `management/univention-directory-reports/`
* `base/univention-python/` (`uldap.py`, `password.py`, `dn.py`)
* `base/univention-lib/` (`python/`)
* `base/univention-config-registry/` (`python/`)
* `base/univention-policy/`:
  `python-lib/policy_result.py` and the C tool `univention-policy-result` it runs
* `base/univention-licence/`:
  the C license check, used through the `univention.license` Python extension
* `base/univention-debug-python/`, `base/univention-ipcalc/`,
  `services/univention-admin-diary/` (`python/admindiary/`)
* `management/univention-portal/udm/`:
  the UDM modules `portals/*` with their syntax, schema and LDAP ACL.
  The image build registers them from `/src` as LDAP extensions,
  and the listener installs copies, not links.
  The rest of `management/univention-portal/` (the portal server and frontend)
  isn't in the image.
* `management/univention-directory-notifier/` (C, `src/`):
  serves the LDAP transaction log to listeners on TCP port 6669.
* `management/univention-directory-listener/` (C, `src/`, and `python/`):
  runs the listener modules as `root` for every LDAP change,
  among them `listener/` of the UDM, REST API and LDAP directories above.

`management/univention-ldap-overlay-memberof/` contains no code:
it is a transitional package
since its configuration moved into `management/univention-ldap/`.
The memberOf overlay itself is upstream OpenLDAP.

The image runs the C code
(`univention-policy-result`, the license and debug extensions,
the notifier and the listener)
from the UCS 5.2-8 packages built from these directories, not from `/src`.
`univention_policy_result` is built with AddressSanitizer
(`base/univention-policy/tools/Makefile.am`).
On kernels with `vm.mmap_rnd_bits=32`
its ASan runtime (GCC 12) crashes at random at process start,
so in the image a script runs it again in that case:
`/usr/bin/univention_policy_result` is `/usr/local/sbin/policy-result-retry`,
the binary is `/usr/bin/univention_policy_result.asan`.
Such a crash at start is not a finding.

## Out of scope

* Every other directory of the repository, for example
  `base/` and `management/` packages not listed above, `services/`
  except `univention-admin-diary`, `container/`, `doc/`, `mail/`, `monitoring/`,
  `packaging/`, `saml/`, and `test/`.
* `unittests/` and `tests/` directories inside the packages in scope.
* Third-party software: OpenLDAP, Python, Tornado, and other Debian packages.
* The UMC web frontend (JavaScript) and Apache.
* The deliberately weak settings of this test image:
  the fixed password `univention`, the root CA key in the image,
  LDAP without TLS between the REST API and slapd on `127.0.0.1`.

## How to exercise it

* `nubus-services` starts slapd, the Directory Notifier, the Directory Listener,
  the REST API, and Apache.
  Run it first; it is safe to run again.
  `systemctl` and `service` call it.
* REST API: `http://127.0.0.1:9979/udm/`,
  with OpenAPI schema at `/udm/openapi.json`
  and an HTML interface for browsers.
  Through Apache, as on UCS:
  `https://ucs.univention-organization.intranet/univention/udm/`.
* LDAP: `ldap://127.0.0.1:389/`, `ldaps://127.0.0.1:636/`, `ldapi:///`.
* Accounts, all with password `univention`:
  `cn=admin,dc=univention-organization,dc=intranet` (LDAP root),
  `Administrator` (member of `Domain Admins`),
  `ucs$` (the host account of the Primary Directory Node, in `DC Backup Hosts`).
  Create unprivileged and delegated users
  with the API or with `udm users/user create`.
* Logs: `/var/log/univention/`.
* Tests of the REST API:
  `cd /opt/container-udm-rest && pytest tests/integration`
  (API integration tests of Nubus for Kubernetes),
  `ucs-test -E dangerous -s udm-rest`
  (the UCS tests in `test/ucs-test/tests/73_udm-rest/`,
  without `04_python_udm_api_client_compatibility`, which needs network access),
  `cd /src/management/univention-directory-manager-rest && pytest unittests`.
* Tests of the UDM library, which call it directly instead of through HTTP:
  `cd /usr/share/ucs-test/59_udm && pytest -c ../pytest.ini --confcutdir=.. -p ucs_test_oss_scanner -n=4 --dist loadgroup [0-9]*.py`
  (a selection of the UCS tests in `test/ucs-test/tests/59_udm/`:
  users, groups, containers, computers,
  DNS, DHCP, shares, policies, syntax, blocklists, roles),
  `cd /src/management/univention-directory-manager-modules && pytest --doctest-modules --doctest-ignore-import-errors -o doctest_optionflags="ALLOW_BYTES ALLOW_UNICODE" modules unittests`
  (unit tests and the doctests of the modules,
  among them the syntax classes in `syntax.py`).
  New tests can use the fixtures of the UCS tests,
  for example `udm` to create objects.
* After changing a file in `/src`, run `nubus-services restart`.
  slapd.conf is rendered from the templates in `/src` at each start.

## How we rate severity

* Critical: remote code execution,
  or reading or changing directory data, without authentication;
  authentication bypass;
  a path from any non-administrative account
  to `Domain Admins` or `cn=admin` rights.
* High: an authenticated user exceeding their rights,
  for example a user outside the authorized groups getting data,
  a delegated administrator acting outside their delegation,
  or anyone but administrators reading password hashes or Kerberos keys;
  LDAP filter or DN injection that crosses an ACL or authorization boundary;
  code execution that requires an authorized but not fully trusted account.
* Medium: stored or reflected XSS in the HTML interface;
  denial of service without authentication;
  disclosure of non-secret attributes
  to authenticated users who shouldn't see them.
* Low: denial of service that requires authentication;
  missing hardening without a demonstrated impact.
* Not a vulnerability:
  anything `Domain Admins` or `cn=admin` can do within their rights.

## Anything to leave alone

* Findings that depend only on the test image's configuration
  listed under "Out of scope".
