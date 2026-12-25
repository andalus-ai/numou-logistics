# Original source reconciliation audit

**Audit date:** 2026-12-25  
**Historical source inspected:** `andalus-ai/numu` commit `12ce98aff7cc3f86e1263de1697cb9733a243e57`  
**Target inspected:** `andalus-ai/numou-logistics` default branch `main`

## Current target state

The earlier bootstrap-only status is obsolete. PR [#2](https://github.com/andalus-ai/numou-logistics/pull/2) is merged and its changed-file manifest confirms a partial Courier source recovery:

- Courier application POM, command handlers, application ports/public APIs, webhook authentication, and application tests.
- Courier domain POM and a subset of domain types including COD, partner/agreement, rate-card, route-plan, delivery-task, dispatch-wave, and hub concepts.
- Migration checklist updates.

The current `main` branch still does not contain a root `pom.xml` or `courier/pom.xml`. Both migrated child POMs declare parent `tech.kayys.numou:numou-fms:0.1.0-SNAPSHOT` with `../pom.xml`, which cannot resolve because the expected parent reactor is absent. The merged manifest does not include the PostgreSQL adapter, SQL migrations, or a complete domain/application source closure. Therefore the extraction is present but not independently buildable based on the current repository state.

## Historical source baseline

At historical commit `12ce98aff7cc3f86e1263de1697cb9733a243e57` (2026-11-02), both `logistics/` and `transport/` existed.

The historical logistics reactor contained:
- `numou-fleet`
- `numou-courier-domain`
- `numou-courier-application`
- `numou-courier-postgres-adapter`
- a separate BOM POM

The historical passenger transport reactor was separate and contained its own domain, SPI, application, Quarkus runtime, PostgreSQL adapter, and payment adapter.

The recursive historical inventory recorded 216 files under `logistics/` (178 Java files, 54 Java test files, and 29 SQL migrations) and 62 files under `transport/`. These counts are an inventory baseline, not a recommendation to copy every module into this repository.

The historical parent used `tech.kayys.numou:numou-framework:0.1.0-SNAPSHOT` and a relative path into the old monorepo. Those coordinates and paths must not be assumed valid in the standalone repositories.

## Ownership interpretation

- **Logistics/Courier:** shipment and consignment lifecycle, parcel movement, carrier/service selection, tracking milestones, delivery attempts, proof-of-delivery references, returns, claims, and logistics exceptions.
- **Passenger Transport:** separate capability; do not fold into Courier based only on shared movement terminology.
- **Mobility:** drivers, vehicles, trip execution, and live location. Historical Fleet code requires explicit ownership review before extraction.
- **Supply Chain:** inventory, warehouse, fulfillment, and stock invariants.
- **Finance:** authoritative payments, ledger postings, receivables/payables, and settlement accounting.
- **CRM:** party/customer identity and profile references.
- **Document:** durable evidence/document storage and retrieval.
- **Shared foundation/security/workflow:** tenancy, identity/authorization contracts, audit, messaging/outbox primitives, and workflow orchestration.

## Dependency findings

- The migrated Courier domain POM depends on `numou-foundation` and `numou-organization-domain`, both at `${project.version}`, while retaining the obsolete `numou-fms` parent.
- The migrated Courier application POM depends on the domain module and `numou-organization-domain`, also retaining the obsolete parent.
- The current `numou-organization` root POM still uses the old `numou-framework` parent and relative path `../core/framework/pom.xml`.
- Attempts to read root POMs from `numou-parent`, `numou-bom`, and `numou-foundation` repositories did not resolve at those repository names/default paths. Do not conclude that the artifacts do not exist elsewhere; their canonical repository names and publication coordinates remain unverified.
- The historical PostgreSQL adapter used Quarkus Arc, Scheduler, JDBC PostgreSQL, Flyway, and Testcontainers. Do not copy its versions blindly; verify the current baseline first.

## Migration gates

1. Inventory every historical Courier source, test, resource, SQL migration, service descriptor, and module POM.
2. Compare the recovered historical revision with later commits that changed Courier paths; the recovered commit is a known source point, not proof of latest completeness.
3. Reconcile all dependencies against current extracted repositories and published artifacts.
4. Preserve package/API compatibility where consumers exist.
5. Preserve tenant scoping, idempotency, outbox atomicity, authorization, webhook replay protection, and proof-of-delivery evidence integrity.
6. Migrate adapter code, migrations, tests, and fixtures with the implementation.
7. Establish a standalone Maven reactor and verify a clean build and tests before adding new capability milestones.

## Next implementation step

Complete the historical Courier dependency/source closure and identify canonical current parent/BOM/foundation/organization artifacts. Then create the missing parent/reactor POMs and migrate the PostgreSQL adapter/migrations only when their dependency baseline is verified. Do not advance to new release-governance features until this gate passes.
