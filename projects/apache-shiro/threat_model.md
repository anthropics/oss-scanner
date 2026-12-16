# Threat model

The canonical model is https://shiro.apache.org/security-model.html. This file summarizes it for the scanner.

## What this project does and where untrusted input enters
- Shiro is a Java security library embedded in an application. It is not a standalone server.
- Shiro trusts application code that calls Shiro, configuration (INI, properties, Spring beans, CDI), the JVM and OS, and Realm implementations with their backing data stores.
- Anything an end user sends over the network is untrusted. That includes credentials, session IDs, RememberMe cookies, request paths (especially encoded or ambiguous ones), the Host header, ports and schemes derived from the request, and X-Forwarded-Proto.
- In-scope adversaries are an unauthenticated network user and an authenticated user with limited privileges. The question is whether either can bypass authentication, escape their authorization, fixate or hijack a session, or break a cryptographic guarantee Shiro makes.

## Components that matter most / least
- Most important are `web` (filter chains, path matching, InvalidRequestFilter, session cookies), `core` (authentication, authorization, WildcardPermission, sessions, RememberMe), `crypto` (hashing, ciphers, PasswordService) and `support` (Jakarta EE, Spring, Guice integrations).
- `samples`, `integration-tests`, `test-coverage` and `tools` are not shipped as library code and are out of scope.

## How to exercise it
- Unit tests live under each module's `src/test`. Run one module offline with `./mvnw -DskipITs -pl <module> test`.
- `integration-tests` need app servers and containers that are not available in the scan.

## How you rate severity
- Critical. Unauthenticated authentication bypass or remote code execution reachable with a default or common configuration.
- High. Authorization bypass (for example path matching that lets a request skip a filter chain), session fixation or hijacking, or a broken cryptographic guarantee.
- Medium. Issues that need an unusual but legitimate configuration, or denial of service from a single request.
- Low. Hardening that does not violate a documented guarantee.

## Anything to leave alone
These are known non-findings. See the security model page for details.
- Username enumeration through different "unknown account" and "incorrect password" errors.
- Usernames or session IDs in logs.
- Shiro version disclosure.
- Deprecated hash algorithms such as MD5 and SHA-1 being available in the hashing API.
- RememberMe not counting as full authentication. This is by design.
- Weak configurations an operator chooses through pluggable cryptography.
- Missing CSRF protection, MFA or account lockout.
- CORS preflight requests skipping HTTP auth filters when `allowPreFlightRequests=true`.
- Path traversal inside downstream frameworks such as Spring MVC.
- Annotations not enforced outside the invoked method or its class. This is a regular bug, not a vulnerability.
- Anything that requires control of application code, configuration, realm data, the JVM, or local shell access.
