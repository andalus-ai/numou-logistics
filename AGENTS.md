# Agent and contributor instructions

## Mission

Build the Numou Logistics capability as a reusable, production-grade module set. Keep the repository focused on logistics-domain ownership; do not turn it into a second copy of Numou core, Supply Chain, Mobility, CRM, Finance, Identity, Document, or Asset.

## Required workflow

1. Inspect the current repository, its parent/BOM conventions, and the corresponding source in the original `andalus-ai/numu` repository before changing implementation.
2. Prefer a cohesive milestone with tests and documentation over many tiny changes.
3. Preserve existing public APIs unless a migration is explicitly planned and documented.
4. For each milestone, record changed modules, dependency changes, migration notes, test commands, and known limitations in the pull request.
5. Never claim tests, builds, releases, or CI passed unless the result was observed.

## Architecture rules

- Keep domain model and policies independent from REST, messaging, persistence, and framework adapters.
- Enforce tenant isolation in application/service boundaries and persistence queries. Never derive authorization from an untrusted request field.
- Validate state transitions centrally; avoid scattered status-string mutation.
- Use stable identifiers and explicit time semantics. Preserve event occurrence time separately from processing/recording time where relevant.
- Make externally retried commands idempotent. Define idempotency scope and conflict behavior.
- Use transactional outbox/inbox patterns for reliable cross-capability integration where atomicity is required.
- Audit material business transitions without leaking secrets or unnecessary personal data.
- Version published API/event contracts and provide compatibility/migration tests.
- Do not access another capability's tables or repositories directly. Integrate through its published API, event, or contract.
- Keep persistence migrations additive and review rollback/forward-compatibility implications.
- Do not create duplicate Money, Party, Customer, Driver, Vehicle, Inventory, Asset, Document, Identity, or Workflow domain models when an owning Numou capability exists.

## Dependency discipline

- Verify artifact coordinates and versions from the actual Numou parent/BOM and published repositories.
- Prefer BOM-managed dependencies; do not pin versions independently without a documented reason.
- Avoid dependency cycles. Shared contracts belong in the owning capability or an explicitly approved contract artifact.
- Keep optional integrations behind ports/adapters so the core logistics domain can be used independently.

## Testing expectations

- Unit-test domain invariants and lifecycle transitions.
- Test tenant isolation, authorization boundaries, idempotency, duplicate/out-of-order event handling, and failure/retry behavior.
- Add persistence, API, and event contract tests for adapters.
- Add integration tests for cross-capability contracts without requiring production credentials.
- Include migration tests when schema changes are introduced.

## Documentation

Update the README, architecture notes, and DOMAIN-CAPABILITY-MATRIX.md when ownership, dependencies, public contracts, or module structure changes. Keep examples aligned with actual APIs; label proposed interfaces as proposals until implemented.

## Current bootstrap constraint

The repository was empty when bootstrapped. Do not invent the old Maven module tree or dependency coordinates. First reconcile the logistics source from `andalus-ai/numu`, then establish a verified build before adding implementation.
