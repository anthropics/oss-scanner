# How we would like reports written

## Layout and length
Keep each report short: one root cause per report. Use these sections in this order:
1. Summary
2. Affected component and version
3. Deployment and attacker position
4. Reproduction
5. Impact
6. Suggested fix

## What every report should state
- The commit on `master` that you reproduced on.
- The exact deployment and configuration:
  - which components run (master, volume, filer, S3, IAM, WebDAV, SFTP, admin, Go or Rust volume server)
  - which ports the attacker can reach
  - which authentication is enabled (S3 identities, bucket policies, JWT signing, mTLS)
- The attacker's starting position: unauthenticated, a valid low-privilege S3 user, a different tenant's identity, an admin, or someone on the internal cluster network.
- The trust boundary crossed, for example "S3 identity A reads identity B's bucket without a grant".
- A minimal working reproduction: the commands to start the cluster and the requests to send (curl, aws CLI or a small Go test). Then the observed result against the expected result.

## Style
- Plain text, no tables.
- Start the title with the component, for example "s3api:", "iam:", "volume (Rust):" or "sftpd:".
- If the finding needs an internal port with no control enabled on it, or needs admin access, say so plainly at the top. Do not present it as a remote vulnerability.
