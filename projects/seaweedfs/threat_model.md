# Threat model

This summarizes the project's SECURITY.md (https://github.com/seaweedfs/seaweedfs/blob/master/SECURITY.md), which is authoritative.

## What this project does and where untrusted input enters
SeaweedFS is a distributed blob, file and object store. It ships as one Go binary, `weed`, with subcommands for each component, plus a Rust volume server in `seaweed-volume/` that can replace `weed volume`.

The cluster components are meant to run on a trusted network: master (HTTP 9333 and gRPC 19333), volume servers (8080 and 18080) and the raw filer API (8888 and 18888). These internal APIs are not an authentication boundary unless the operator turns on a control, such as volume or filer JWT signing in `security.toml` (`weed/security/`), or mTLS on gRPC. Exposing an internal port to untrusted clients is a deployment mistake, not a vulnerability.

Untrusted clients are expected to reach these client-facing gateways:
- the S3 API (`weed s3`, or `weed server -s3`, port 8333; `weed/s3api/`), including SigV4 and SigV2 header and presigned-URL authentication, POST policy uploads, bucket policies, ACLs, Object Lock, SSE-C, SSE-KMS and SSE-S3
- the IAM API (`weed/iamapi/`, `weed/iam/`), including STS and OIDC
- WebDAV (`weed webdav`, `weed/server/webdav_*`) and SFTP (`weed sftp`, `weed/sftpd/`) when they are configured with users
- the admin web UI (`weed admin`, `weed/admin/`) when it has a password set
- volume and filer HTTP endpoints, only when JWT signing is enabled for them

## Components that matter most / least
In priority order:
1. S3 authentication and authorization: signature verification, identity and action checks, bucket policy and IAM policy evaluation (`weed/s3api/auth_*`, `weed/s3api/policy_engine/`, `weed/iam/`).
2. Data isolation between S3 identities and buckets, including copy, multipart, versioning and list paths.
3. Object Lock, retention and legal hold, where configured.
4. Server-side encryption key handling.
5. JWT checks on volume and filer writes and reads when enabled, in both the Go and Rust volume servers.
6. WebDAV, SFTP and admin UI authentication.
7. Path handling that could escape a configured root or the data directories.

Lower priority but in scope: the FUSE mount (`weed mount`), replication and backup, and message-queue components.

Out of scope: `unmaintained/`, `test/`, `docker/`, `k8s/`, `terraform/`, `other/`, example configs, and the `weed shell` admin CLI (it already has full cluster access).

## How to exercise it
- All-in-one dev cluster with S3: `weed mini -dir=/tmp/sw` (S3 on 8333, filer on 8888, master on 9333).
- With explicit identities: `weed server -dir=/tmp/sw -s3 -s3.config=/src/docker/compose/s3.json`. Use one low-privilege identity as the attacker and another as the victim.
- Rust volume server: `weed-volume` (built from `seaweed-volume/`) takes the same flags as `weed volume`.
- Unit tests live next to the code (`go test ./weed/s3api/...` and so on). The `test/s3/` suites need a running server.
- The image runs as root, so tests that expect a permission error fail there, for example the Rust test `storage::store::tests::test_mount_volume_by_id_continues_past_open_failure`. These are not findings.

## How you rate severity
A finding must cross a boundary SeaweedFS is meant to enforce, in a documented secure configuration. Give each report the deployment, which ports the attacker can reach, the attacker's starting position, and the trust boundary crossed.

- **Critical:** unauthenticated remote code execution. Unauthenticated read, write or delete of arbitrary objects through the S3 API when authentication is configured. Bypass of S3 signature verification.
- **High:**
  - one S3 identity reading, writing or deleting another identity's data without a grant
  - privilege escalation from a normal S3 or IAM user to admin
  - Object Lock or retention bypass in compliance mode
  - SSE key disclosure
  - writing outside the data or root directories from a client-facing gateway
  - remotely triggered data loss or corruption by a low-privilege authenticated user
- **Medium:**
  - bypass of an explicitly enabled internal control (volume or filer JWT, gRPC mTLS, admin UI password) by someone on the internal network
  - a crash (panic) of a client-facing gateway from a single small request
  - governance-mode retention bypass without the bypass permission
- **Low:** disclosure of metadata such as bucket names, object keys, internal paths or versions to an authenticated user who should not see it. Resource exhaustion that needs sustained high-volume traffic.

## Anything to leave alone
Do not report:
- attacks that need direct access to an internal port (master, volume, raw filer, gRPC) when no control is enabled on it
- anything that needs full master, filer or volume server access, admin credentials, or `weed shell`
- insecure example or test configurations, default dev credentials in `docker/`, or `weed mini` defaults
- local-only impact on a host the attacker already controls
- dependency CVEs that SeaweedFS code does not reach
- differences from AWS S3 behavior that do not cross a security boundary
- missing hardening (headers, rate limits, TLS defaults) without a demonstrated exploit
