# Numou Logistics

Numou Logistics owns shipment and consignment orchestration, parcel movement, carrier/service selection, tracking milestones, delivery attempts, proof-of-delivery references, returns, claims, and logistics exceptions.

> **Repository status:** Courier source, PostgreSQL adapter, and 27 Flyway migrations have been recovered across the merged extraction and the open recovery PRs. A standalone Maven reactor is now proposed in PR #5, but dependency resolution and the build are not yet verified. Do not treat this as a release candidate.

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

## Extraction and build status

- [PR #2](https://github.com/andalus-ai/numou-logistics/pull/2) merged: initial Courier domain/application recovery.
- [PR #3](https://github.com/andalus-ai/numou-logistics/pull/3) merged: source audit and extraction documentation.
- [PR #4](https://github.com/andalus-ai/numou-logistics/pull/4) merged: exact historical Courier Flyway migrations V1–V27.
- [PR #5](https://github.com/andalus-ai/numou-logistics/pull/5) open: restores 22 PostgreSQL adapter production classes and 20 tests, and proposes the standalone Maven reactor.

The PR #5 branch adds a root `numou-logistics` reactor and `courier` aggregator. All Courier modules inherit through the repository reactor; the root uses the canonical shared `tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT` rather than copying the parent POM. The shared parent is maintained in `andalus-ai/numu/core/parent`.

**Remaining build blockers:**
- The shared parent is published through Numou Core GitHub Packages; Maven must be configured with authenticated access to that repository before parent resolution.
- `numou-foundation` is produced by the Numou Core reactor and must be available at the matching snapshot version.
- `numou-organization-domain` is still referenced by Courier, but the current standalone `numou-organization` repository retains its legacy parent. Its publishable artifact coordinates and compatibility are not yet established. No guessed package endpoint is configured.
- No Maven build, unit test, or PostgreSQL integration test is claimed as passing.

See [AGENTS.md](AGENTS.md), [DOMAIN-CAPABILITY-MATRIX.md](DOMAIN-CAPABILITY-MATRIX.md), [docs/source-audit.md](docs/source-audit.md), [docs/migration-checklist.md](docs/migration-checklist.md), and [docs/maven-build.md](docs/maven-build.md).

## Development

Before release or new business features, resolve the organization dependency publication path, configure authenticated access to verified Numou packages, then run a clean reactor build and the PostgreSQL/Testcontainers suite. Record exact commands and results in the PR.
