# Numou Logistics

Numou Logistics owns shipment and consignment orchestration, parcel movement, carrier/service selection, tracking milestones, delivery attempts, proof-of-delivery references, returns, claims, and logistics exceptions.

> **Repository status:** partial Courier source recovery is merged; the standalone Maven build is not yet wired or verified. Do not treat the current source tree as a release candidate.

## Scope and ownership

| Capability | System of record |
|---|---|
| Shipment, consignment, parcel lifecycle, carrier/service selection, tracking | **numou-logistics** |
| Inventory, warehouse stock, reservations, fulfillment inventory | **numou-supply-chain** |
| Drivers, vehicles, trip execution, live mobility/location | **numou-mobility** |
| Customer and party profiles | **numou-crm** and agreed party contracts |
| Identity and authorization | **numou-identity** / **numou-security** |
| Payments, receivables, payables, ledger, settlement accounting | **numou-finance** |
| Durable document/evidence storage | **numou-document** |
| Shared tenancy, audit, messaging, workflow primitives | Numou core/foundation and workflow capabilities |

Logistics may reference these capabilities through published contracts. It must not copy their domain entities, persistence models, or business rules. Passenger transport remains a separate capability; do not fold it into Courier. Do not revive the historical Fleet module wholesale where it overlaps Mobility.

## Architecture invariants

1. Tenant identity is explicit and authorized at every tenant-owned boundary.
2. Retried commands are idempotent with documented scope and conflict behavior.
3. State transitions are validated, auditable, and time-aware.
4. State changes and integration events use a transactional outbox when atomicity is required.
5. Cross-capability workflows use versioned contracts/events, not direct table or repository access.
6. Domain logic remains independent of transport, persistence, and framework adapters.
7. Consume only verified Numou artifacts and BOM-managed versions; never guess Maven coordinates.

## Current implementation status

PR [#2](https://github.com/andalus-ai/numou-logistics/pull/2) is merged. It recovered a partial slice of historical Courier domain and application code, including shipment booking/quoting, delivery task assignment, hub/dispatch concepts, proof-of-delivery application flow, webhook authentication, and related tests.

The migration is incomplete:
- The target repository has no root `pom.xml` or `courier/pom.xml` reactor.
- The migrated child POMs still reference the obsolete `numou-fms:0.1.0-SNAPSHOT` parent via `../pom.xml`.
- The PostgreSQL adapter, SQL migrations, and remaining source/test closure are not yet present in the merged extraction.
- Current parent/BOM/foundation/organization coordinates and compatibility have not been verified.
- No Maven build or test result is claimed.

See [AGENTS.md](AGENTS.md), [DOMAIN-CAPABILITY-MATRIX.md](DOMAIN-CAPABILITY-MATRIX.md), [docs/source-audit.md](docs/source-audit.md), and [docs/migration-checklist.md](docs/migration-checklist.md).

## Development

Do not add new business behavior or M08 release governance on top of an unbuildable source extraction. First complete the Courier source/dependency inventory, establish a valid standalone Maven reactor against verified artifacts, and pass a clean build and tests. Record actual commands and results in the PR.
