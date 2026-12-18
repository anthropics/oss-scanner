# How we would like reports written

## Layout and length
- Sections in this order: Summary, Affected component, Attacker's starting position, Reproduction, Impact.

## What every report should state
- The attacker's starting position: unauthenticated, a logged-in non-admin user with which permissions and visibility, or a client of a proxied host.
- The API path and method or the nginx configuration that reaches the faulty code.
- Whether the finding needs a non-default setting (for example OIDC, `OIDC_SKIP_MFA` or a custom nginx configuration).

## Style
- One root cause per report.
