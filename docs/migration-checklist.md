# Original Numou source migration checklist

Preserve the original implementation and its contracts rather than silently replacing it.

## Source inventory and history

- [x] Locate a source-bearing historical revision: `andalus-ai/numu@12ce98aff7cc3f86e1263de1697cb9733a243e57`.
- [x] Record historical Logistics and separate passenger Transport module layouts.
- [x] Confirm the recovered history includes M54 shipment authorization and M55 partner-webhook authentication changes.
- [x] Identify historical adapter behavior added by PRs #444/#455 (outbox), #1006/#1048 (booking idempotency), and #1312 (hub operations).
- [ ] Complete a path-level history comparison for every Courier source/resource/migration path; verify latest source per path.
- [ ] Complete recursive inventory of Courier domain/application/adapter Java sources, tests, resources, SQL migrations, service descriptors, and POM references.
- [ ] Identify public API, event, and database compatibility constraints.
- [ ] Review Fleet overlap with Mobility; do not migrate Fleet wholesale.

## Current extraction status

- [x] Partial Courier source recovery merged in [PR #2](https://github.com/andalus-ai/numou-logistics/pull/2).
- [x] Application commands/handlers, ports/public API, webhook authentication, tests, and a subset of domain types are present on `main`.
- [ ] Complete remaining Courier domain/application sources and tests.
- [ ] Migrate the complete PostgreSQL adapter, including shipment/hub persistence, outbox operations, HTTP event publisher, SQL migrations, and adapter integration tests.
- [ ] Add missing root and `courier/` Maven reactor POMs after dependency coordinates are verified.
- [ ] Remove obsolete `numou-fms` parent and old monorepo relative-path assumptions.

## Dependency reconciliation

- [ ] Identify canonical current parent and BOM repositories/artifact coordinates.
- [ ] Verify Foundation and organization artifact coordinates, versions, and API compatibility.
- [ ] Verify Security vault/secret-resolution contracts; depend on the owning security API, do not copy vault persistence or crypto implementation.
- [ ] Verify workflow/Gamelan integration only if required by the recovered Courier source.
- [ ] Replace monolith-internal dependencies with published capability contracts.
- [ ] Remove direct cross-capability persistence access and check dependency cycles.

## Behavior and migration safeguards

- [ ] Preserve public package/API contracts unless a staged migration is approved.
- [ ] Preserve tenant isolation and authorization at every application boundary.
- [ ] Preserve idempotency key scope, request fingerprint conflict behavior, and transactional rollback.
- [ ] Preserve transactional outbox/inbox semantics and event publication retry behavior.
- [ ] Preserve timestamped webhook signature validation, tenant-scoped secret resolution, and replay-window checks.
- [ ] Preserve proof-of-delivery evidence references and audit semantics.
- [ ] Keep schema/data migration explicit and reversible where practical.

## Verification and release

- [ ] Build from a clean checkout using the verified parent/BOM.
- [ ] Run unit, integration, architecture, and contract tests.
- [ ] Run PostgreSQL/Testcontainers integration tests, including idempotency and outbox behavior.
- [ ] Verify standalone and embedded packaging where supported.
- [ ] Add CI/package publication only after build and release conventions are confirmed.
- [ ] Record exact test commands, observed results, and limitations in the migration PR.

## Dependency observations

- The merged Courier child POMs still reference `tech.kayys.numou:numou-fms:0.1.0-SNAPSHOT` via a missing `../pom.xml` parent.
- The domain POM references `numou-foundation` and `numou-organization-domain` at `${project.version}`.
- The application POM references the Courier domain and `numou-organization-domain` at `${project.version}`.
- The historical PostgreSQL adapter depends on both domain and application contracts, Quarkus Arc/Scheduler/JDBC PostgreSQL/Flyway, and Testcontainers. The historical plugin uses `${quarkus.platform.version}`.
- The current `numou-organization` root POM still inherits from the old `numou-framework` reactor. The extracted repositories therefore do not yet demonstrate a uniform standalone parent/BOM convention.
- Canonical parent/BOM/Foundation repository names and artifact coordinates remain unverified. Do not guess replacement coordinates or Quarkus versions.
- Security vault implementation belongs to the Security capability. Logistics should integrate through `CourierWebhookSecretResolver`/the agreed security contract, not duplicate key storage or crypto.
- No successful Maven build or test result is claimed. This is not a release candidate.


## Extraction update — 2026-12-26

- [x] Recover exact Courier Flyway migrations V1–V27 (merged in [PR #4](https://github.com/andalus-ai/numou-logistics/pull/4)).
- [x] Recover 22 PostgreSQL adapter production classes and 20 adapter tests on the open [PR #5](https://github.com/andalus-ai/numou-logistics/pull/5).
- [x] Identify the canonical shared Maven parent source: `andalus-ai/numu/core/parent/pom.xml`, coordinates `tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT`.
- [x] Add a proposed root Logistics reactor, Courier aggregator, and adapter POM on PR #5; replace legacy `numou-fms` child-parent references with the local reactor.
- [ ] Configure authenticated GitHub Packages repository access in Maven settings/CI so the shared parent can resolve before the project model is loaded.
- [ ] Verify clean-room resolution of `numou-foundation:0.1.0-SNAPSHOT` from Numou Core Packages.
- [ ] Resolve the standalone `numou-organization-domain` publication/build path. The current organization repository still uses its old monorepo parent; do not invent coordinates or repository endpoints.
- [ ] Run Maven validate/compile and unit tests after all external dependencies resolve.
- [ ] Run PostgreSQL/Testcontainers integration tests and record actual results.
- [ ] Reconcile PR #5 with PR #4 already merged; PR #5 branch includes the same migration history.
## Upstream package resolution update — 2026-12-27

- [x] Confirm Organization now has a standalone Maven reactor and a declared `numou-organization-domain:0.1.0-SNAPSHOT` artifact on `main` (merged Organization PR #1).
- [x] Trace Organization Domain's transitive dependencies to Numou Core (`numou-foundation`, `numou-ecosystem-domain`) and Numou Identity (`numou-identity-domain`).
- [x] Add the Organization and Identity GitHub Packages repositories to the Logistics root POM.
- [x] Add Logistics Maven verification workflow with aligned repository/server IDs for Core, Organization, and Identity.
- [x] Document local Maven settings and the exact upstream dependency graph.
- [ ] Configure `NUMOU_PACKAGES_READ_TOKEN` with read access to all three package repositories in the Logistics repository settings.
- [ ] Configure the same token in Organization CI, then run its Maven workflow and publish the Organization snapshot artifacts.
- [ ] Verify Core, Organization, and Identity `0.1.0-SNAPSHOT` artifacts are available from a clean Maven local repository.
- [ ] Run Logistics Maven `validate` and `verify`; inspect and fix all compile, unit-test, and Testcontainers failures.
- [ ] Record successful CI run IDs and actual package-resolution evidence before calling the Logistics reactor buildable.