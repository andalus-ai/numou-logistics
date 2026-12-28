# Original source reconciliation audit

**Audit date:** 2026-12-25  
**Historical source inspected:** `andalus-ai/numu` commit `12ce98aff7cc3f86e1263de1697cb9733a243e57`  
**Target inspected:** `andalus-ai/numou-logistics` default branch `main`

## Current target state

PR [#2](https://github.com/andalus-ai/numou-logistics/pull/2) is merged and its changed-file manifest confirms a partial Courier source recovery:

- Courier application POM, command handlers, application ports/public APIs, webhook authentication, and application tests.
- Courier domain POM and a subset of domain types including COD, partner/agreement, rate-card, route-plan, delivery-task, dispatch-wave, and hub concepts.
- Migration checklist updates.

The current `main` branch still does not contain a root `pom.xml` or `courier/pom.xml`. Both migrated child POMs declare parent `tech.kayys.numou:numou-fms:0.1.0-SNAPSHOT` with `../pom.xml`, which cannot resolve because the expected parent reactor is absent. The merged manifest does not include the PostgreSQL adapter, SQL migrations, or a complete domain/application source closure. The extraction is therefore not independently buildable based on the current repository state.

## Historical source baseline and revision comparison

At historical commit `12ce98aff7cc3f86e1263de1697cb9733a243e57` (2026-11-02), both `logistics/` and `transport/` existed. The historical logistics reactor contained `numou-fleet`, `numou-courier-domain`, `numou-courier-application`, `numou-courier-postgres-adapter`, and a separate BOM POM. Passenger Transport was a separate reactor.

The recursive historical inventory recorded 216 files under `logistics/` (178 Java files, 54 Java test files, and 29 SQL migrations) and 62 files under `transport/`. These counts are an inventory baseline, not a recommendation to copy every module.

The commit search for Courier changes in the original repository identifies `12ce98a` as the latest returned Courier-related commit. It merges the M54 authorized shipment capability work; the immediately preceding M55 webhook-authentication work is also in the same source history. This is a strong recovery point, but a full path-scoped history audit is still required before calling it definitively the latest source for every Courier file.

Relevant historical merged changes found through PR manifests:

| Historical PR | Verified changed paths / behavior | Extraction implication |
|---|---|---|
| [#444](https://github.com/andalus-ai/numu/pull/444) | Courier outbox PostgreSQL integration test | Preserve outbox integration behavior and tests. |
| [#455](https://github.com/andalus-ai/numu/pull/455) | `CourierOutboxOperations`, `HttpCourierEventPublisher`, end-to-end tests | Adapter includes outbox persistence and event publishing, not just shipment CRUD. |
| [#1006](https://github.com/andalus-ai/numu/pull/1006) | PostgreSQL idempotency contract test | Preserve DB-level booking idempotency contract. |
| [#1048](https://github.com/andalus-ai/numu/pull/1048) | JDBC shipment idempotency integration test | Preserve tenant-scoped key/fingerprint behavior and rollback assertions. |
| [#1312](https://github.com/andalus-ai/numu/pull/1312) | Adapter POM and `JdbcHubOperationsStore` | Adapter depends on application contracts as well as domain; hub persistence is part of the recovered source. |
| [#1622](https://github.com/andalus-ai/numu/pull/1622) | Shipment capability authorization API and tests; M54/M55 docs and webhook auth | Keep authorization in the application capability boundary and preserve webhook authentication/replay checks. |
| [#1625](https://github.com/andalus-ai/numu/pull/1625) | Tenant-scoped webhook secret resolver/authenticator/verifier and tests, alongside shared security-vault work | The Logistics extraction must retain the secret-resolution port and depend on the owning security contract rather than copy the vault implementation. |

These PR manifests are a targeted history sample, not a complete list of every Courier file or migration. In particular, the PostgreSQL adapter's complete source/test/resource manifest and all 29 historical SQL migrations still need a recursive inventory.

The historical parent used `tech.kayys.numou:numou-framework:0.1.0-SNAPSHOT` and a relative path into the old monorepo. Those coordinates and paths must not be assumed valid in standalone repositories.

## Ownership interpretation

- **Logistics/Courier:** shipment and consignment lifecycle, parcel movement, carrier/service selection, tracking milestones, delivery attempts, proof-of-delivery references, returns, claims, logistics exceptions, and shipment idempotency.
- **Passenger Transport:** separate capability; do not fold into Courier based only on shared movement terminology.
- **Mobility:** drivers, vehicles, trip execution, and live location. Historical Fleet code requires explicit ownership review before extraction.
- **Supply Chain:** inventory, warehouse, fulfillment, and stock invariants.
- **Finance:** authoritative payments, ledger postings, receivables/payables, and settlement accounting.
- **CRM:** party/customer identity and profile references.
- **Document:** durable evidence/document storage and retrieval.
- **Security:** secret vault/key storage implementation. Logistics owns the webhook authentication policy/port, not a duplicate vault.
- **Shared foundation/workflow:** tenancy, audit, messaging/outbox primitives, and workflow orchestration.

## Dependency findings

- The migrated Courier domain POM depends on `numou-foundation` and `numou-organization-domain`, both at `${project.version}`, while retaining the obsolete `numou-fms` parent.
- The migrated Courier application POM depends on the domain module and `numou-organization-domain`, also retaining the obsolete parent.
- The historical PostgreSQL adapter POM depends on both Courier domain and Courier application, plus Quarkus Arc, Scheduler, JDBC PostgreSQL, Flyway, JUnit, and Testcontainers. Its historical Quarkus plugin version is supplied by `${quarkus.platform.version}`; do not hardcode a replacement until the current platform BOM is verified.
- The current `numou-organization` root POM still uses the old `numou-framework` parent and relative path `../core/framework/pom.xml`.
- Attempts to read root POMs from repositories named `numou-parent`, `numou-bom`, and `numou-foundation` did not resolve at those assumed repository names/default paths. This does not prove the artifacts do not exist elsewhere; canonical repository names and publication coordinates remain unverified.
- The adapter's historical behavior includes PostgreSQL outbox operations, HTTP event publication, shipment booking idempotency, and hub operations. Do not reduce extraction to adding only a JDBC repository class.

## Migration gates

1. Inventory every historical Courier source, test, resource, SQL migration, service descriptor, and module POM.
2. Compare the recovered historical revision with later commits that changed Courier paths; confirm latest source per path.
3. Reconcile all dependencies against current extracted repositories and published artifacts.
4. Preserve package/API compatibility where consumers exist.
5. Preserve tenant scoping, idempotency fingerprint/conflict behavior, outbox atomicity, authorization, webhook replay protection, and proof-of-delivery evidence integrity.
6. Migrate adapter code, migrations, tests, and fixtures with the implementation.
7. Establish a standalone Maven reactor and verify a clean build and tests before adding new capability milestones.

## Next implementation step

Complete a path-level Courier inventory, including the PostgreSQL adapter's complete Java/test/resource and migration manifest. Then recover the adapter and SQL migrations as a source-preserving unit, reconcile the application/security contracts, and establish a standalone Maven reactor against verified artifacts. Do not advance to release-governance features until this gate passes.

## Extraction update — 2026-12-26

- PR [#4](https://github.com/andalus-ai/numou-logistics/pull/4) is merged. The current `main` branch now contains the exact Courier Flyway migration chain V1–V27.
- PR [#5](https://github.com/andalus-ai/numou-logistics/pull/5) remains open and carries 22 PostgreSQL adapter production Java files, 20 adapter test files, and the recovered adapter README. Its branch also contains the migrations for a self-contained review, although PR #4 already landed them on `main`.
- PR #5 now proposes `pom.xml`, `courier/pom.xml`, and the adapter POM, and changes the domain/application module parents to a standalone reactor. The root inherits from the shared `tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT` defined at `andalus-ai/numu/core/parent/pom.xml`.
- The shared parent declares Java 21, Quarkus BOM `4.0.2`, JUnit BOM `5.11.0`, AssertJ `3.26.3`, and compiler/Surefire plugin management. These are values observed in the current shared parent source, not independently verified package-resolution results.
- Numou Core workflows define validation, snapshot publication, and clean-room package-consumer checks for the shared parent/Core artifacts. The Logistics reactor still needs authenticated GitHub Packages access configured for parent resolution.
- The Courier domain/application POMs continue to depend on `numou-foundation` and `numou-organization-domain` at `${project.version}`. Foundation is built by Numou Core; the organization repository still inherits its legacy monorepo parent, so its independently consumable artifact and publication path remain a blocker.
- The historical adapter POM was restored as a source of dependency intent: domain + application, Quarkus Arc/Scheduler/JDBC PostgreSQL/Flyway, JUnit, and Testcontainers. The Quarkus plugin continues to use the shared `quarkus.platform.version` property. Testcontainers remains at the historical `1.20.2` version.
- No Maven build, test, package resolution, or PostgreSQL integration run is claimed. The reactor structure is proposed, not yet proven buildable.

### Dependency/release gates still open

1. Configure Maven settings/CI credentials and an active repository profile so Maven can resolve `numou-parent` before it reads the root project model.
2. Verify that `numou-foundation:0.1.0-SNAPSHOT` is present in the Numou Core package repository and resolves from a clean local Maven repository.
3. Establish a supported standalone publication/build path for `numou-organization-domain`; do not add a guessed repository URL or substitute a duplicate organization model.
4. Run `mvn -B -ntp -f pom.xml -DskipTests validate`, then compile/unit tests, then PostgreSQL/Testcontainers tests. Record actual outcomes and repair any source or dependency gaps.
5. Reconcile PR #5 with merged PR #4 before merge; PR #5 branch contains the migrations already merged through PR #4.
## Upstream Maven dependency audit — 2026-12-27

- The current `andalus-ai/numou-organization` `main` branch now has a standalone reactor (merged PR #1, `build(organization): establish standalone Maven reactor`). Its root POM inherits `tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT`, defines `numou-organization-domain:0.1.0-SNAPSHOT`, and declares GitHub Packages distribution to `https://maven.pkg.github.com/andalus-ai/numou-organization`.
- Organization's `organization-domain/pom.xml` depends on `numou-foundation`, `numou-ecosystem-domain`, and `numou-identity-domain`, all at `${project.version}`. Foundation and Ecosystem Domain are built in Numou Core; Identity Domain is built in `andalus-ai/numou-identity`.
- Organization's current Maven verify workflow run fails at `Configure authenticated Numou package repositories` because `NUMOU_PACKAGES_READ_TOKEN` is missing; the Maven verify step is skipped. This confirms the source-level standalone reactor exists, but does not prove any upstream snapshot package was published.
- Logistics PR for package wiring adds the Organization and Identity GitHub Packages repositories alongside Core. This is the verified transitive dependency closure for the current Courier Domain -> Organization Domain -> Foundation/Ecosystem/Identity chain.
- Logistics Maven CI uses the same `NUMOU_PACKAGES_READ_TOKEN` secret and aligned repository IDs. It intentionally fails early when the secret is absent rather than reporting a false build pass.
- No successful Logistics Maven resolution, compilation, test, or publication is claimed. Upstream package publication and token availability remain environment-dependent gates.