# Original source reconciliation audit

**Audit date:** 2026-12-12  
**Current source inspected:** `andalus-ai/numu/main`  
**Recovered historical source inspected:** `andalus-ai/numu` commit `12ce98aff7cc3f86e1263de1697cb9733a243e57`  
**Target inspected:** `andalus-ai/numou-logistics`

## Findings

1. The target `numou-logistics` repository was empty before the foundation bootstrap.
2. The current `numu/main` tree contains no `logistics/` or `transport/` source directory and no root Maven `pom.xml`. The historical source must not be inferred from current-main documentation alone.
3. **A source-bearing historical commit has now been identified:** `12ce98aff7cc3f86e1263de1697cb9733a243e57` (2026-11-02). At that revision, both `logistics/` and `transport/` exist in the repository tree.
4. The historical `logistics/pom.xml` defines a `numou-fms` reactor with:
   - `numou-fleet`
   - `numou-courier-domain`
   - `numou-courier-application`
   - `numou-courier-postgres-adapter`
   - a separate `bom/pom.xml`
5. The historical `transport/pom.xml` defines a separate `numou-transport` reactor with:
   - `transport-domain`
   - `transport-spi`
   - `transport-application`
   - `transport-runtime-quarkus`
   - `transport-postgres-adapter`
   - `transport-payment-adapter`
6. A recursive Git tree inventory of that commit confirms **278 tracked files** across the two capability roots: **216 under logistics/** and **62 under transport/**. The Logistics subtree contains 178 Java files, 54 Java test files, and 29 SQL migration files; the Transport subtree contains 46 Java files, 10 Java test files, and 6 SQL migration files. These counts include module POMs and documentation and are a source inventory baseline, not a claim that all modules should be copied into this repository.

The historical parent references `tech.kayys.numou:numou-framework:0.1.0-SNAPSHOT` and a relative path into the old `core/framework` tree. That parent is not a valid dependency assumption for the new standalone repository. Maven coordinates, framework APIs, Java/Quarkus baseline, and transitive dependencies must be reconciled against current extracted repositories before copying build files.
7. The historical `logistics/README.md` describes broad Fleet Management features, but it is not a reliable module specification. Treat implementation and tests as source of truth, not the README's completion claims.
8. The monorepo retains Courier/Transportation architecture and milestone documentation, including:
   - `docs/architecture/ADR-002-neutral-supply-chain-logistics.md`
   - `docs/architecture/SUPPLY-CHAIN-BOUNDARIES.md`
   - `docs/architecture/CARGO-COURIER-MILESTONE-7.md` and `CARGO-COURIER-MILESTONE-8.md`
   - `docs/courier/M53-shipment-booking-idempotency.md`
   - `docs/courier/M54-shipment-capability-authorization-boundary.md`
   - `docs/courier/M55-partner-webhook-authentication.md`
9. The current monorepo also has a `.github/workflows/transport-domain.yml` workflow referencing `transport/pom.xml`, which is absent from current `main`. Do not copy this workflow as-is.

## Architectural interpretation

Keep capability ownership explicit and avoid reviving the old FMS aggregate as a single owner of every operational concern:

- **Logistics/Courier:** shipment and consignment lifecycle, parcel movement, carrier/service selection, tracking milestones, delivery attempts, proof-of-delivery references, returns, claims, and logistics exceptions.
- **Transport:** scheduled passenger transport, route/service catalog, trips, seat/booking orchestration only where that is the actual historical domain. It is a distinct capability and should not be folded into Courier merely because both involve movement.
- **Mobility:** driver, vehicle, trip execution, and live location capabilities.
- **Supply Chain:** inventory, warehouse, fulfillment, and stock invariants.
- **Finance:** authoritative payments, ledger postings, receivables/payables, and settlement accounting.
- **CRM/Customer:** party and customer identity/profile references.
- **Document:** durable evidence/document storage and retrieval.
- **Shared foundation/security/workflow:** tenancy, identity/authorization contracts, audit, messaging/outbox primitives, and workflow orchestration.

The target repository is named `numou-logistics`; therefore do not silently absorb the historical passenger `transport` capability or duplicate Mobility's fleet/driver execution ownership. Record a separate extraction decision for Transport after inspecting its consumers and current repository destination.

## Migration gates

Before moving source:

1. Inventory every Java source, test, resource, SQL migration, service descriptor, and module POM under the historical directories.
2. Identify the latest source-bearing revision and compare it with later commits that changed those paths. The commit above is a verified recovery point, not yet proof that it is the latest complete revision.
3. Trace dependencies to current repositories and published artifacts; remove stale relative paths and old snapshot-only assumptions.
4. Preserve package/API compatibility where consumers exist; do not rename public contracts as part of a mechanical extraction.
5. Preserve tenant scoping, idempotency, outbox atomicity, authorization, replay protection, and delivery-evidence integrity.
6. Port tests and migrations with the implementation; add build verification before declaring the extraction complete.
7. Keep Transport and Fleet/Mobility boundaries explicit and document any deferred capability rather than creating placeholder modules.

## Extraction scope decision

The first extraction milestone for this repository should recover only the Courier shipment capability and its tests/migrations. The historical Fleet module is not to be copied wholesale: its driver, vehicle, route, and geofence models overlap with the newer Mobility capability and require an explicit ownership review. The separate Transport reactor is passenger transport, not parcel/courier logistics; keep it out of this repository unless a later dependency/consumer audit proves a justified shared boundary.

## What remains unverified

- Whether a later historical commit contains additional source changes after the recovered commit.
- Whether the old Transport capability has already been extracted to another repository.
- Exact current published Maven coordinates and compatible Java/Quarkus versions for every dependency.
- Full source/test/migration dependency closure and whether the historical code builds independently of the old monorepo parent.
- Current consumer compatibility and whether any public API/event contracts require a staged migration.

## Next implementation step

Perform a full recursive inventory of the historical `logistics/` source at the recovered commit and compare later Courier/Transport commits. Then prepare a source-preserving extraction into this repository, updating parent/BOM/dependency wiring only after verifying the current dependency repositories. Do not hand-rewrite domain logic or invent replacement Maven coordinates.
