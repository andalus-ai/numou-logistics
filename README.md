# Numou Logistics

Numou Logistics owns shipment and consignment orchestration, parcel movement, carrier/service selection, tracking milestones, delivery attempts, proof-of-delivery references, returns, claims, and logistics exceptions.

> **Repository status:** Courier domain/application, PostgreSQL adapter, and 27 Flyway migrations have been recovered. The standalone Maven reactor is on `main`. Upstream package repository wiring and a Maven verification workflow are proposed in the current PR. A successful build or published dependency resolution is not yet verified.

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
| Shared tenancy, audit, messaging, workflow primitives | Numou Core/foundation and workflow capabilities |

Logistics may reference these capabilities through published contracts. It must not copy their domain entities, persistence models, or business rules. Passenger transport remains a separate capability; do not fold it into Courier. Do not revive the historical Fleet module wholesale where it overlaps Mobility.

## Architecture invariants

1. Tenant identity is explicit and authorized at every tenant-owned boundary.
2. Retried commands are idempotent with documented scope and conflict behavior.
3. State transitions are validated, auditable, and time-aware.
4. State changes and integration events use a transactional outbox when atomicity is required.
5. Cross-capability workflows use versioned contracts/events, not direct table or repository access.
6. Domain logic remains independent of transport, persistence, and framework adapters.
7. Consume only verified Numou artifacts and BOM-managed versions; never guess Maven coordinates.

## Extraction and build status

- [PR #2](https://github.com/andalus-ai/numou-logistics/pull/2) merged: initial Courier domain/application recovery.
- [PR #3](https://github.com/andalus-ai/numou-logistics/pull/3) merged: source audit and extraction documentation.
- [PR #4](https://github.com/andalus-ai/numou-logistics/pull/4) merged: exact historical Courier Flyway migrations V1–V27.
- [PR #5](https://github.com/andalus-ai/numou-logistics/pull/5) merged: 22 PostgreSQL adapter production classes, 20 tests, and the standalone Maven reactor.
- Current PR adds Core, Organization, and Identity package resolution plus Maven CI.

## Maven dependency graph

- Shared parent and Foundation/Ecosystem Domain: Numou Core package repository.
- Organization Domain: Numou Organization package repository.
- Identity Domain: Numou Identity package repository (transitive through Organization Domain).

The Organization repository now has a standalone reactor and declares `numou-organization-domain:0.1.0-SNAPSHOT` plus its GitHub Packages publication target. Its latest Maven workflow currently fails before Maven starts because the package-read secret is absent. Artifact publication and availability are therefore still unverified. Logistics must not duplicate Organization or Identity domain types to work around this.

See [AGENTS.md](AGENTS.md), [DOMAIN-CAPABILITY-MATRIX.md](DOMAIN-CAPABILITY-MATRIX.md), [docs/source-audit.md](docs/source-audit.md), [docs/migration-checklist.md](docs/migration-checklist.md), and [docs/maven-build.md](docs/maven-build.md).

## Development

Configure the `NUMOU_PACKAGES_READ_TOKEN` repository secret with read access to Numou Core, Organization, and Identity GitHub Packages. Then run the Maven verify workflow and resolve any missing published snapshots before adding new Logistics features.
