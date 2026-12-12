# Numou Logistics

Numou Logistics is the logistics capability boundary for shipment, freight, transportation, fulfillment, delivery, and logistics-network operations in the Numou platform.

> **Repository status:** foundation bootstrap. Domain implementation is intentionally staged after the original logistics source and its dependency contracts are reconciled.

## Scope

This repository owns logistics orchestration and logistics-domain records, including:

- Shipment and consignment lifecycle
- Parcel and package handling
- Tracking events and shipment status history
- Freight and transport orders
- Pickup, dispatch, delivery attempts, proof of delivery, returns, and exceptions
- Logistics facilities, routes, service areas, and multi-leg movements
- Logistics-specific service levels, claims, and operational policies

## Capability boundaries

| Capability | System of record |
|---|---|
| Logistics orchestration, shipment, consignment, tracking | **numou-logistics** |
| Inventory, warehouse stock, reservations, fulfillment inventory | **numou-supply-chain** |
| Drivers, vehicles, trip execution, live mobility/location | **numou-mobility** |
| Customer, party, organization, contacts | **numou-crm** (and agreed party contracts) |
| Identity, authentication, authorization | **numou-identity** / **numou-security** |
| Payments, receivables, payables, ledger | **numou-finance** |
| Documents and binary/document lifecycle | **numou-document** |
| Asset ownership and lifecycle | **numou-asset** |
| Workflow runtime and orchestration primitives | Numou workflow / Gamelan integration |
| Shared tenancy, audit, messaging, foundational contracts | Numou core/foundation |

Logistics may reference these capabilities through published contracts. It must not copy their domain entities, persistence models, or business rules.

## Architecture principles

1. Tenant identity is explicit at every tenant-owned boundary; never trust a tenant identifier supplied without authorization context.
2. Commands are idempotent where retries or external delivery are possible.
3. State transitions are validated, auditable, and time-aware.
4. Integration events are emitted through a transactional outbox when state changes and event publication must be atomic.
5. External contracts are versioned; internal implementation details are not exposed as public APIs.
6. Cross-capability workflows use contracts/events rather than direct access to another module's repositories or tables.
7. Keep domain logic independent of transport, persistence, and framework adapters.
8. Do not invent dependency coordinates: consume only artifacts published by the corresponding Numou repositories/BOM.

## Repository status and next steps

The repository was empty at bootstrap. This initial milestone establishes the ownership boundary and engineering guardrails. The next milestone must reconcile and migrate the existing logistics source from the original Numou repository before adding new domain behavior.

See:

- [AGENTS.md](AGENTS.md) for contributor and agent instructions
- [DOMAIN-CAPABILITY-MATRIX.md](DOMAIN-CAPABILITY-MATRIX.md) for ownership and integration boundaries
- [docs/architecture.md](docs/architecture.md) for the target module architecture

## Development

Build instructions will be finalized when the existing Maven module structure and published parent/BOM coordinates are verified. Do not add guessed Maven dependencies or claim a green build before that verification.
