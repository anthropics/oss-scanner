# Crawler

Crawler is a PHP library for discovering and fetching links from websites. The initial URL may be application-controlled or user-supplied. Remote HTML, links, redirects, response headers, robots.txt, and sitemap XML are untrusted.

## Trust boundaries

Review URL parsing and normalization, resolving relative links, redirect handling, crawl-profile decisions, robots handling, sitemap parsing, and resource limits. Relevant code is in `src/Crawler.php`, `src/Concerns/`, `src/CrawlProfiles/`, `src/Handlers/`, and `src/UrlParsers/`. Check whether remote content can bypass a configured crawl restriction, expose credentials, cause unintended local file access, or defeat configured limits.

Crawling makes outbound HTTP requests by design. The library is not a general SSRF firewall. Distinguish unrestricted requests allowed by the caller's configuration from bypasses of a specific configured restriction. Callback code, custom middleware, custom renderers, and credentials configured by the application are trusted unless a finding demonstrates an attacker-controlled path into them. Robots rules express crawl policy, not authentication or authorization.

## Exercising the project

The checkout and Composer dependencies are in `/src`. Run `vendor/bin/pest` there. Most tests use fake responses; local integration tests start their own PHP server under `tests/TestServer/`. The request-mirror integration tests require an external service and skip themselves when it is unreachable, as expected during an offline scan.

The optional Browsershot dependency is intentionally not installed: the default test suite includes a test asserting its absence. `src/JavaScriptRenderers/` remains in scope for source review; reproductions requiring a real browser need an additional browser environment. Cloudflare rendering requires an external service and cannot be exercised against that service offline.

Assess severity using demonstrated attacker control, deployment prerequisites, and impact. Separate library vulnerabilities from application decisions to crawl arbitrary URLs and from vulnerabilities in upstream HTTP clients or browser engines.
