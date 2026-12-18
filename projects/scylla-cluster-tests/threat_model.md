# Threat model: SCT (scylla-cluster-tests)

## What this project does and where untrusted input enters
SCT is ScyllaDB's test framework. `sct.py` reads a test's YAML configuration, provisions database, loader
and monitor machines on AWS, GCE, Azure, OCI, Kubernetes or local Docker, drives load (cassandra-stress,
scylla-bench, YCSB, latte and others), injects faults ("nemesis"), collects logs to S3, and reports results
to Argus. It runs in Jenkins and on engineers' machines, with cloud credentials.

It is not a network service. Untrusted or semi-trusted input enters through:
- **Output of the machines it controls**: command output over SSH, database logs, `nodetool` and API
  responses, monitoring data. A compromised or misbehaving node should not be able to run code on the
  machine running SCT.
- **Test configuration and job parameters**: YAML files under `test-cases/` and `configurations/`, and
  values passed in from Jenkins parameters or pull requests (backend, versions, AMIs, image names).
- **Archives and files it downloads**: log bundles, SSTable archives, monitoring snapshots and
  certificates, from S3, cloud storage or nodes.

## Components that matter most
1. **Remote command building**: `sdcm/remote/`, `sdcm/cluster*.py`, `sdcm/utils/`. Of interest: a config
   value or a node's output that is put into a shell command without quoting and changes the command
   (on the SCT host or on a node).
2. **Archive extraction and file handling**: `sdcm/logcollector.py`, `sdcm/remote/docker_cmd_runner.py`,
   `sdcm/utils/common.py`, `sdcm/monitorstack/restore.py`, `sdcm/utils/sstable/`. Of interest: path traversal
   on extraction, and files written outside their directory.
3. **Parsing**: YAML loading of configs and node output (`yaml.load` with an unsafe loader), log and event
   parsers in `sdcm/sct_events/` and `sdcm/db_log_reader.py`. Of interest: code execution or super-linear time
   from crafted content.
4. **Secrets**: cloud credentials, SSH keys, Argus tokens and database passwords. Of interest: secrets
   written to logs, events, Argus results or uploaded log bundles.
5. **Certificates and TLS**: `sdcm/provision/helpers/certificate.py`. Of interest: weak key generation or
   private keys left readable.

## How to exercise it
- The image is the published hydra image with the checkout at `/src`. Unit tests are
  `python -m pytest -m "not integration" unit_tests/unit` from `/src`; many need Docker or cloud
  credentials and fail or skip without them.
- Most functions that build commands can be called directly with a fake remoter; see `unit_tests/unit/`.

## How we rate severity
- **Critical**: code execution on the SCT host from output of a node or a downloaded file.
- **High**: shell injection from a test configuration value or job parameter; path traversal when
  extracting a downloaded archive; secrets leaked into uploaded logs or Argus.
- **Medium**: secrets leaked into local logs; crafted node output that crashes or hangs a test run.
- **Low**: robustness issues without a security effect.

## Anything to leave alone
- Anyone who can edit SCT code, its Jenkins pipelines or the hydra image already runs code with SCT's
  credentials.
- Nemesis and fault injection that intentionally break the cluster under test.
- Test machines being reachable from the SCT host: that is how SCT works.
- `docs/`, `jupyter/`, `argus_report_templates/` and `unit_tests/` themselves.
