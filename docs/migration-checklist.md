# Original Numou source migration checklist

Use this checklist before implementing new Logistics behavior. The repository bootstrap must not silently replace existing functionality.

## Source inventory

- [ ] Locate all logistics Maven modules and source packages in `andalus-ai/numu`.
- [ ] Record each module's POM, artifact ID, package namespace, and dependency graph.
- [ ] Inventory domain entities, enums, value objects, services, repositories, migrations, APIs, events, and configuration.
- [ ] Identify tests and fixtures; record baseline build/test results.
- [ ] Identify public API and database compatibility constraints.
- [ ] Search for duplicated code now owned by Supply Chain, Mobility, CRM, Finance, Document, Asset, Identity, or core.

## Dependency reconciliation

- [ ] Verify the currently published Numou parent and BOM coordinates.
- [ ] Verify Foundation and workflow/Gamelan artifact availability and compatible versions.
- [ ] Replace monolith-internal dependencies with published capability contracts.
- [ ] Remove direct cross-capability persistence access.
- [ ] Check for dependency cycles and duplicate shared types.

## Migration

- [ ] Preserve behavior and public contracts unless a breaking change is approved.
- [ ] Move code in coherent bounded-context increments.
- [ ] Keep schema/data migration explicit and reversible where practical.
- [ ] Add tenant isolation and authorization tests at each application boundary.
- [ ] Add idempotency, outbox/inbox, replay, and lifecycle regression tests.
- [ ] Update docs and examples to match implemented APIs.

## Verification and release

- [ ] Build from a clean checkout using the verified parent/BOM.
- [ ] Run unit, integration, architecture, and contract tests.
- [ ] Verify packaging for standalone and embedded use where supported.
- [ ] Add CI, release, and package publication only after build coordinates and release conventions are confirmed.
- [ ] Record test output and known limitations in the migration PR.


## M1 extraction progress (2026-12-12)

- [x] Located a source-bearing historical revision: `andalus-ai/numu@12ce98aff7cc3f86e1263de1697cb9733a243e57`.
- [x] Recorded the Courier module inventory and separated the passenger Transport scope.
- [x] Began a byte-preserving source copy under `courier/` on branch `feat/courier-m1-source-extraction`.
- [ ] Complete the remaining Courier domain and PostgreSQL adapter files, including all migrations and tests.
- [ ] Reconcile the old `numou-fms` parent and snapshot dependencies with current standalone parent/BOM conventions.
- [ ] Verify dependency artifacts and repository publication before finalizing Maven coordinates.
- [ ] Run a clean Maven build and all available tests; do not mark migration complete before this passes.

### Dependency observations

- The historical Courier domain POM depends on `numou-foundation` and `numou-organization-domain`.
- The current `numou-organization` repository still declares its parent as the old `numou-framework` reactor, while current `numou-identity` and `numou-mobility` use a standalone `numou-parent` plus imported `numou-bom`. These conventions are not yet uniform across the extracted repositories.
- The historical PostgreSQL adapter uses Quarkus Arc, Scheduler, JDBC PostgreSQL, Flyway, and Testcontainers. Its Quarkus platform version must come from the verified current parent/BOM, not be guessed here.
- The current organization artifact is named `numou-organization-domain`; verify package/API compatibility before assuming the historical dependency is drop-in compatible.

This branch is an in-progress source migration, not yet a buildable release candidate. Files copied so far retain their historical contents and package names; they have not yet been mechanically rewritten to new dependency versions.
