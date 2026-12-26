# Threat model: coodie

## What this project does and where untrusted input enters
coodie is an object-document mapper for ScyllaDB and Apache Cassandra, modelled on Beanie: documents are
Pydantic models, and coodie turns them into CQL for schema management (`CREATE`/`ALTER`/`DROP`), queries and
batches, through one of several drivers (scylla-driver, cassandra-driver, acsylla, the Rust driver). It also
ships `coodie`, a schema migration command-line tool.

Untrusted input enters through:
- **Values** the application passes from its users into documents, `filter()` and `find()` keyword
  arguments, updates and batch operations. coodie must send them as bound parameters, never as CQL text.
- **Rows** returned by the database, which coodie validates into Pydantic models.

Trusted: the application's model classes and their field names, table and keyspace names, table options,
the migration files and the command-line arguments of the `coodie` tool (whoever runs it already controls
the schema).

## Components that matter most
1. **CQL building**: `src/coodie/cql_builder.py`, `src/coodie/sync/query.py`, `src/coodie/aio/query.py`,
   `src/coodie/batch.py`. Of interest: a user-supplied value, or a filter lookup built from user input
   (operators, `__in` lists, token ranges, `LIMIT`/`PER PARTITION LIMIT` values), that ends up in the CQL text
   instead of a bound parameter and changes the statement.
2. **Identifier quoting**: `quote_ident` and `qualified_name` in `cql_builder.py`. Of interest: a name that
   escapes its quotes, in case an application builds names from data.
3. **Driver adapters**: `src/coodie/drivers/`. Of interest: parameters or paging state handled differently
   from the other drivers in a way that changes what a statement reads or writes.
4. **Result handling**: `src/coodie/results.py`, `types.py`, `usertype.py`, `fields.py`. Of interest:
   database rows that bypass model validation.

Less important: the migration tool (`src/coodie/migrations/`), which loads and runs Python migration files by
design.

## How to exercise it
- `pytest tests` from `/src` runs the unit suite; integration tests need a live ScyllaDB and are deselected.
- `tests/test_cql_builder.py` and `tests/test_query.py` show how to build statements without a database:
  call the builder or a query set and inspect the CQL text and parameter list.

## How we rate severity
- **Critical**: CQL injection from a document value or a filter value with default settings.
- **High**: CQL injection that needs an unusual but documented API; a write or delete that reaches rows
  outside the documented filter.
- **Medium**: a value that makes coodie build an invalid statement the database rejects (denial of
  service for that request); validation bypassed for rows read back.
- **Low**: unexpected exceptions and other robustness issues.

## Anything to leave alone
- Migration files and the `coodie` CLI running code from them: that is their purpose.
- Model definitions, field names and table options taken from untrusted input: the application owns them.
- Vulnerabilities in Pydantic or the drivers themselves.
- `benchmarks/`, `demos/`, `docs/` and `tests/`.
