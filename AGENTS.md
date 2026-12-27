# Agent and contributor instructions

## Mission

Build Numou Logistics as a reusable capability for shipment and consignment orchestration. Keep ownership separate from Supply Chain, Mobility, passenger Transport, CRM, Finance, Identity, Document, Asset, and Numou Core.

## Required workflow

1. Inspect current repository code and historical source in `andalus-ai/numu` before changing implementation.
2. Verify parent, BOM, artifact coordinates, and package publication state from their actual owning repositories.
3. Work in cohesive milestones with tests and documentation.
4. Preserve public APIs and package names unless a migration is explicitly planned and documented.
5. Record changed modules, dependency changes, migration notes, test commands, and known limitations in each PR.
6. Never claim builds, tests, releases, or CI passed unless the result was observed.

## Architecture rules

- Keep domain and application logic independent of REST, messaging, persistence, and framework adapters.
- Enforce tenant isolation at application and persistence boundaries; never trust an unverified tenant ID from request data.
- Validate lifecycle transitions centrally and preserve event occurrence time separately from processing time.
- Make externally retried commands idempotent with explicit scope and conflict semantics.
- Use transactional outbox/inbox patterns where reliable event delivery is required.
- Audit material business transitions without leaking secrets or unnecessary personal data.
- Version published API/event contracts and test compatibility.
- Never access another capability's tables or repositories directly.
- Do not duplicate Money, Party, Customer, Driver, Vehicle, Inventory, Asset, Document, Identity, or Workflow models.
- Keep passenger Transport out of this repository. Do not import historical Fleet wholesale; reconcile Mobility ownership first.

## Dependency discipline

- Shared parent: `tech.kayys.numou:numou-parent:0.1.0-SNAPSHOT` from Numou Core.
- Shared Foundation and Ecosystem artifacts come from Numou Core.
- Organization artifacts come from Numou Organization; Identity artifacts come from Numou Identity.
- Keep Maven repository IDs aligned between POMs, `~/.m2/settings.xml`, and CI.
- Prefer BOM-managed versions; avoid independently pinning framework versions.
- A POM declaration or distribution target is not proof that a package was published.
- Do not invent artifact coordinates, versions, or package endpoints.
- Avoid dependency cycles and duplicate shared types.
- Keep optional integrations behind ports/adapters.

## Testing expectations

- Unit-test domain invariants and lifecycle transitions.
- Test tenant isolation, authorization, idempotency, duplicate/out-of-order events, and retry behavior.
- Add persistence, API, event-contract, and migration tests with their adapters.
- Test cross-capability contracts without production credentials.
- Run the full Maven reactor with PostgreSQL/Testcontainers before claiming readiness.

## Current migration/build gate

The historical Courier source, adapter, and V1–V27 migrations are recovered; PR #5 added the standalone reactor and is merged. The remaining gate is verified upstream Maven package resolution. Organization now has a standalone reactor, but its latest Maven workflow fails during credential setup because `NUMOU_PACKAGES_READ_TOKEN` is absent; therefore do not assume Organization artifacts have been published. Logistics CI requires the same secret with read access to Core, Organization, and Identity packages. See [docs/maven-build.md](docs/maven-build.md) and [docs/migration-checklist.md](docs/migration-checklist.md).
