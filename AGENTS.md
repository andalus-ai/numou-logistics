# Agent and contributor instructions

## Mission

Build Numou Logistics as a reusable capability for shipment and consignment orchestration. Keep ownership separate from Supply Chain, Mobility, passenger Transport, CRM, Finance, Identity, Document, Asset, and Numou core.

## Required workflow

1. Inspect the current repository and the historical source in `andalus-ai/numu` before changing implementation.
2. Verify current parent, BOM, and dependency artifact coordinates from their actual owning repositories; do not infer them from old monorepo POMs.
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

- Verify parent/BOM coordinates and artifact availability from current repositories.
- Prefer BOM-managed versions; avoid independently pinning framework versions.
- Avoid dependency cycles and duplicate shared types.
- Keep optional integrations behind ports/adapters.
- Historical `numou-fms` and `numou-framework` snapshot references are not valid evidence of a current standalone build.

## Testing expectations

- Unit-test domain invariants and lifecycle transitions.
- Test tenant isolation, authorization, idempotency, duplicate/out-of-order events, and retry behavior.
- Add persistence, API, event-contract, and migration tests with their adapters.
- Test cross-capability contracts without production credentials.

## Current migration gate

PR #2 merged a partial Courier source recovery. It is not a buildable release candidate: the root and `courier/` parent POMs are absent, child POMs reference the obsolete `numou-fms` parent, and the PostgreSQL adapter/migrations are not yet migrated. Before adding new features, complete the source/dependency closure, establish a verified Maven reactor, and run a clean build plus tests. Update the migration checklist and source audit as evidence changes.
