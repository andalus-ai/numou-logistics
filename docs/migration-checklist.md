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
