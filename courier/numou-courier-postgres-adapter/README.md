# Courier PostgreSQL adapter — extraction status

This module is being recovered from the historical Numou monorepo. The Java source and tests in
this directory preserve the historical `tech.kayys.numou.courier.adapter.postgres` package and
are intended to retain the existing JDBC, outbox, delivery, hub-operations, and proof-of-delivery
contracts.

## Recovered source

- All 22 historical production Java files are restored.
- All 20 historical adapter tests are restored, including PostgreSQL/Testcontainers integration
  coverage, migration contract tests, outbox publication tests, shipment-booking idempotency tests,
  and tenant-boundary tests.
- The 27 Flyway migrations are tracked in the companion migration-recovery change; do not assume
  they are present on every branch until that change is merged.

## Build status

This source recovery does not yet establish a buildable standalone Maven module. The historical
adapter POM inherits from the former monorepo `numou-fms` parent, and the extracted repository
still needs a verified parent/BOM and dependency-publication baseline. Do not replace those with
guessed coordinates or versions. Resolve the reactor and dependency graph in a separate change,
then run the full unit and PostgreSQL integration test suite.

## Ownership and safety

- Courier/Logistics owns shipment, parcel, tracking, hub operations, delivery, and outbox behavior.
- Proof-of-delivery records retain evidence references; durable document storage belongs to the
  Document capability.
- Secret vault implementation belongs to Security; partner authentication should consume the
  existing secret-resolution contract.
- Preserve tenant scoping, idempotency, transactional outbox semantics, and audit behavior.
- Verify the Flyway schema history before applying recovered migrations to any existing database.
