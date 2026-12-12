# Logistics domain and capability matrix

This matrix defines intended ownership. It is an architecture boundary, not a claim that every capability is implemented.

## Logistics-owned domains

| Domain | Responsibilities | Explicit exclusions |
|---|---|---|
| Shipment | Shipment identity, origin/destination references, service selection, lifecycle | Customer master data; inventory ownership |
| Consignment | Grouping of shipment units under a transport/delivery movement | Warehouse stock and order fulfillment records |
| Parcel / handling unit | Logistics package identity, dimensions/weight snapshots, handling constraints | Product catalog and inventory item master |
| Tracking | Append-only tracking facts, milestones, status projection, visibility policy | Driver live-location stream |
| Transport order | Logistics request to move freight or shipments; legs and handoff references | Vehicle/driver dispatch execution |
| Freight | Freight service, chargeable characteristics, quote references | Ledger, invoice, payment, tax accounting |
| Delivery | Pickup/delivery task references, attempts, outcomes, proof references | Workforce employment and driver identity |
| Returns | Reverse-logistics movement and return milestones | Refund, credit note, inventory disposition |
| Logistics network | Facility, route/corridor, service-area and transit-handoff definitions | Physical asset registry |
| Exceptions and claims | Delay, loss/damage, exception resolution and claim workflow | Insurance policy administration and financial settlement |

## Cross-repository ownership

| Capability | Owning repository | Logistics integration rule |
|---|---|---|
| Core primitives, tenancy context, shared audit/event infrastructure | `numu` / Numou foundation | Consume stable published contracts only |
| Inventory, warehouse, stock reservation, fulfillment inventory | `numou-supply-chain` | Exchange order/fulfillment references and events; never own stock balances |
| Driver, vehicle, trip execution, geospatial mobility and live location | `numou-mobility` | Refer to driver/vehicle/trip IDs; do not duplicate master records or location stream |
| Customer, person, organization, contact and address master | `numou-crm` and approved Party contracts | Store references and logistics-specific address snapshots only |
| Identity and access management | `numou-identity`, `numou-security` | Delegate identity and authorization; no local credential store |
| Accounting, wallet, payment, receivable/payable and ledger | `numou-finance` | Publish charge/settlement facts through finance contracts; no local ledger |
| Document metadata and document lifecycle | `numou-document` | Store document references for labels, customs files, and proof of delivery |
| Asset registry and lifecycle | `numou-asset` | Refer to facilities/equipment assets when needed; logistics network remains distinct |
| Workflow orchestration | Numou workflow / Gamelan | Delegate long-running workflow execution; keep domain invariants in Logistics |
| Messaging and notifications | Owning Numou messaging capability | Emit notification intents/events; do not own provider credentials or delivery infrastructure |

## Snapshot versus reference

A reference identifies the authoritative record in its owning capability. A snapshot is permitted only when historical reproducibility or operational evidence requires it (for example, the destination address used at dispatch time, declared parcel weight, or service terms accepted at booking).

Snapshots must:
- Be explicitly named and documented as snapshots.
- Record the source identifier and capture time where available.
- Never be used to update the source-of-truth record.
- Be retained according to data minimization and applicable retention policy.

## Integration contracts

Before implementing an integration, document:

1. Producer and consumer ownership.
2. Contract name and version.
3. Tenant propagation and authorization model.
4. Idempotency key and deduplication scope.
5. Event ordering and duplicate/out-of-order behavior.
6. Retry, dead-letter, replay, and operational ownership.
7. Compatibility and deprecation policy.

Do not introduce direct cross-repository database access or circular Maven dependencies.
