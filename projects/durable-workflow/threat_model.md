# Durable Workflow embedded PHP runtime

Durable Workflow is a Laravel package that persists and replays long-running workflow and activity execution. Applications use it for operations such as payments, fulfilment, and data pipelines. The package runs inside a trusted application and its queue workers. Application-authored workflow and activity handlers, the host's database administrators, and PHP code already executing in that same process are trusted.

Review the public package in this checkout. Prioritize tenant and workflow isolation, authorization on package-provided webhook surfaces, parsing and serialization of untrusted payloads, and whether durable state transitions prevent stale workers or repeated deliveries from making unauthorized changes. Assess data disclosure across namespaces, unauthorized state changes, and loss of integrity in persisted workflow history. Treat other repositories, external services and production environments as out of scope. Use local fixtures and synthetic data only.

Dependencies are installed under `/src/vendor`. To run three representative suites offline, use file-backed SQLite and Laravel's array cache.

```sh
export DB_CONNECTION=sqlite DB_DATABASE="$(mktemp /tmp/workflow-scanner.XXXXXXXX)"
export QUEUE_CONNECTION=sync CACHE_DRIVER=array CACHE_STORE=array REDIS_HOST=127.0.0.1
vendor/bin/phpunit tests/Feature/V2/V2EmbeddedNamespaceIsolationTest.php
vendor/bin/phpunit tests/Unit/V2/NamespaceScopeTest.php
vendor/bin/phpunit tests/Unit/V2/CommandIntentTest.php
```

Report findings privately to the configured maintainer contact.
