# Numou Logistics architecture

## Status

Target architecture for the repository bootstrap. The original logistics source and Maven module tree have not yet been migrated or verified. Names below describe logical boundaries, not existing Maven artifact IDs.

## Logical layers

- **Domain:** shipment, consignment, parcel, tracking, transport, delivery, returns, network, and exception policies.
- **Application:** use cases, command/query handlers, lifecycle orchestration, authorization checks, idempotency coordination.
- **Ports/contracts:** repositories, clock/ID providers, event publication, external capability clients, and versioned integration contracts.
- **Adapters:** persistence, REST/GraphQL, messaging, workflow engine, and external provider integrations.

Dependencies point inward: adapters implement ports; domain code does not depend on framework or transport types.

## Suggested bounded modules

| Logical module | Responsibility |
|---|---|
| logistics-shipment | Shipment and consignment lifecycle |
| logistics-parcel | Parcel/handling-unit characteristics and handling policy |
| logistics-tracking | Tracking facts, milestones, and status projection |
| logistics-transport | Freight and transport orders, legs, carrier/service references |
| logistics-delivery | Pickup, dispatch handoff, delivery attempts, proof references, returns |
| logistics-network | Facilities, routes, corridors, service areas |
| logistics-exception | Operational exceptions, claims, resolution policy |
| logistics-integration | Versioned contracts and adapters to other Numou capabilities |

The actual module split must be reconciled with the original repository before artifacts are created. Avoid splitting into many artifacts if the existing codebase and deployment model call for a modular monolith.

## Core invariants

- Tenant-owned records are always scoped by trusted tenant context.
- Shipment/consignment lifecycle transitions are explicit, validated, and auditable.
- Tracking is append-only; corrections are represented as correction/superseding facts rather than destructive history edits.
- Event occurrence time and ingestion/recording time are distinct.
- Duplicate external requests and event deliveries do not create duplicate business effects.
- A status projection is rebuildable from authoritative lifecycle/tracking facts.
- Cross-capability calls never bypass the owning capability's authorization and invariants.
- Proof-of-delivery and customs documents are references to Document-owned records, not copied document blobs.

## Reliability patterns

For state changes that must publish an integration event, persist the state change and outbox record in one transaction. Consumers maintain an inbox/deduplication boundary where at-least-once delivery is possible. Define retry limits, backoff, terminal failure, replay authorization, and tenant scope explicitly.

Long-running processes use the Numou workflow capability. Workflow state is not a substitute for the Logistics domain state machine.

## Deployment

The same domain/application modules should be usable in a standalone logistics service or embedded in a larger Numou deployment. Deployment adapters and runtime packaging must not fork domain rules. Keep tenant, correlation, causation, and actor context explicit across process boundaries.

## Decisions still requiring source reconciliation

- Existing package and Maven artifact names.
- Actual Quarkus / Java baseline and parent/BOM versions.
- Existing public APIs, persistence schema, and event contracts.
- Which modules are independently deployable versus internal modules.
- Compatibility and migration requirements from the original Numou monolith.
