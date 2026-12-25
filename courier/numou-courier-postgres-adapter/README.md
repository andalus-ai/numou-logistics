# Courier PostgreSQL adapter — extraction status

This module is recovered from the historical Numou monorepo. The Java source and tests preserve the historical `tech.kayys.numou.courier.adapter.postgres` package and the existing JDBC, outbox, delivery, hub-operations, and proof-of-delivery contracts.

## Recovered source

- All 22 historical production Java files are restored.
- All 20 historical adapter tests are restored, including PostgreSQL/Testcontainers integration coverage, migration contract tests, outbox publication tests, shipment-booking idempotency tests, and tenant-boundary tests.
- Courier Flyway migrations V1–V27 are merged on `main` in [PR #4](https://github.com/andalus-ai/numou-logistics/pull/4). The PR #5 branch also carries the same migration files so the adapter recovery can be reviewed as a complete source set.
- The adapter POM is reconstructed from the historical POM dependency set and retains its Quarkus plugin version through the shared `quarkus.platform.version` property. Testcontainers remains at the historical `1.20.2` version.

## Build status

PR #5 proposes a standalone root/Courier Maven reactor using the canonical shared `tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT` from `andalus-ai/numu/core/parent`. This avoids copying or forking the shared parent.

The reactor is not yet verified as buildable. Maven needs authenticated GitHub Packages access to resolve the shared parent before loading the root project model. The domain/application modules also depend on `numou-foundation` and `numou-organization-domain` at the same snapshot version. Foundation is owned by Numou Core; the current standalone organization repository still uses its legacy monorepo parent, so the organization artifact publication path remains unresolved.

No Maven build, unit test, or PostgreSQL integration test is claimed as passing. Resolve package access and the organization dependency first, then run the complete reactor and Testcontainers suite.

## Ownership and safety

- Courier/Logistics owns shipment, parcel, tracking, hub operations, delivery, and outbox behavior.
- Proof-of-delivery records retain evidence references; durable document storage belongs to the Document capability.
- Secret vault implementation belongs to Security; partner authentication should consume the existing secret-resolution contract.
- Preserve tenant scoping, idempotency, transactional outbox semantics, and audit behavior.
- Verify the Flyway schema history before applying recovered migrations to any existing database.