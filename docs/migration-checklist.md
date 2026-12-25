# Original Numou source migration checklist

Use this checklist before implementing new Logistics behavior. Preserve the original implementation and its contracts rather than silently replacing it.

## Source inventory

- [x] Locate a source-bearing historical revision: `andalus-ai/numu@12ce98aff7cc3f86e1263de1697cb9733a243e57`.
- [x] Record historical Logistics and separate passenger Transport module layouts.
- [ ] Complete the recursive inventory of all Courier source, tests, resources, SQL migrations, and dependency references.
- [ ] Compare later historical commits that changed Courier paths; confirm whether the recovered revision is the latest complete source.
- [ ] Identify public API, event, and database compatibility constraints.
- [ ] Review Fleet overlap with Mobility; do not migrate Fleet wholesale.

## Current extraction status

- [x] Partial Courier source recovery merged in [PR #2](https://github.com/andalus-ai/numou-logistics/pull/2).
- [x] Application commands/handlers, ports/public API, webhook authentication, tests, and a subset of domain types are present on `main`.
- [ ] Complete remaining Courier domain/application sources and tests.
- [ ] Migrate PostgreSQL adapter, SQL migrations, resources, and adapter integration tests.
- [ ] Add missing root and `courier/` Maven reactor POMs after dependency coordinates are verified.
- [ ] Remove obsolete `numou-fms` parent and old monorepo relative-path assumptions.

## Dependency reconciliation

- [ ] Identify canonical current parent and BOM repositories/artifact coordinates.
- [ ] Verify Foundation and organization artifact coordinates, versions, and API compatibility.
- [ ] Verify workflow/Gamelan integration only if required by the recovered Courier source.
- [ ] Replace monolith-internal dependencies with published capability contracts.
- [ ] Remove direct cross-capability persistence access and check dependency cycles.

## Behavior and migration safeguards

- [ ] Preserve public package/API contracts unless a staged migration is approved.
- [ ] Preserve tenant isolation and authorization at every application boundary.
- [ ] Preserve idempotency scope/conflict behavior and duplicate/out-of-order event handling.
- [ ] Preserve transactional outbox/inbox semantics and webhook authentication/replay protection.
- [ ] Preserve proof-of-delivery evidence references and audit semantics.
- [ ] Keep schema/data migration explicit and reversible where practical.

## Verification and release

- [ ] Build from a clean checkout using the verified parent/BOM.
- [ ] Run unit, integration, architecture, and contract tests.
- [ ] Verify standalone and embedded packaging where supported.
- [ ] Add CI/package publication only after build and release conventions are confirmed.
- [ ] Record exact test commands, observed results, and limitations in the migration PR.

## Dependency observations

- The merged Courier child POMs still reference `tech.kayys.numou:numou-fms:0.1.0-SNAPSHOT` via a missing `../pom.xml` parent.
- The domain POM references `numou-foundation` and `numou-organization-domain` at `${project.version}`.
- The application POM references the Courier domain and `numou-organization-domain` at `${project.version}`.
- The current `numou-organization` root POM still inherits from the old `numou-framework` reactor. The extracted repositories therefore do not yet demonstrate a uniform standalone parent/BOM convention.
- Canonical `numou-parent`, `numou-bom`, and `numou-foundation` repositories/artifacts were not verified at the assumed repository names. Do not guess replacement coordinates or Quarkus versions.
- The historical PostgreSQL adapter used Quarkus Arc, Scheduler, JDBC PostgreSQL, Flyway, and Testcontainers; verify compatible versions before migrating it.

**Status:** partial source recovery is merged, but Maven build wiring and the remaining source closure are incomplete. No successful Maven build or test result is claimed. This is not a release candidate.
