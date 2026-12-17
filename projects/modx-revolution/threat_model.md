# MODX Revolution 3.x

Revolution is a PHP CMS. A single installation can serve multiple sites
(contexts) with different content, users and access policies. Follow the
repository's SECURITY.md for scope.

## Trust boundaries

- Public visitors and signed-in website users have no implicit Manager
  privileges. Access to one context does not grant access to another.
- Manager users can be restricted editors. Distinguish permission to sign
  in from permission to act on a particular resource, element or media
  source. Server-side access checks must hold independently of which
  controls the Manager displays.
- Administrators are trusted. Executing PHP snippets or publishing scripts
  with the corresponding permissions is intended. Distinguish these actions
  from a restricted user gaining capabilities their policy denies.
- Published content may be public. Drafts, restricted resources and private
  user data must retain their access restrictions when cached or reused.

## Scope and impact

Focus on the shipped CMS. Third-party Extras, hosted MODX services,
deployment mistakes, self-XSS, denial of service, brute force and social
engineering are outside this review. Treat the test installation and its
fixture credentials as development infrastructure.

Describe impact in terms of the permissions actually gained, the affected
users or contexts, and any required user interaction. Distinguish anonymous
access from actions requiring a specific delegated role. State whether the
configuration is standard or requires additional policy grants.

## Offline tests

The image includes a disposable installation and database. From /src run:

    service mariadb start
    core/vendor/bin/phpunit --enforce-time-limit -c _build/test/phpunit.xml

The setup script recreates revo_test. It has already run during the build.
