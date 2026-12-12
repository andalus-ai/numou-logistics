# Original source reconciliation audit

**Audit date:** 2026-12-12  
**Source inspected:** `andalus-ai/numu`, default branch `main`  
**Target inspected:** `andalus-ai/numou-logistics`, default branch `main`

## Findings

1. The target `numou-logistics` repository was empty before the foundation bootstrap.
2. The current recursive Git tree for `andalus-ai/numu/main` contains no `logistics/` or `transport/` source directory and no root `pom.xml`.
3. Direct reads of `logistics/pom.xml` and `transport/pom.xml` on the current `numu/main` return 404. Therefore the present branch cannot be used as the source for a direct module copy or a reproducible Maven reactor build.
4. The monorepo still contains substantial Courier/Transportation architecture and milestone documentation. Examples include:
   - `docs/architecture/ADR-002-neutral-supply-chain-logistics.md`
   - `docs/architecture/SUPPLY-CHAIN-BOUNDARIES.md`
   - `docs/architecture/CARGO-COURIER-MILESTONE-7.md` and `CARGO-COURIER-MILESTONE-8.md`
   - `docs/courier/M53-shipment-booking-idempotency.md`
   - `docs/courier/M54-shipment-capability-authorization-boundary.md`
   - `docs/courier/M55-partner-webhook-authentication.md`
5. The documentation describes an established Courier capability: shipment booking and tracking, hub operations, pickup/dispatch, proof of delivery, transactional outbox, partner integration, authorization, and webhook signature verification. It also references a historical `logistics/pom.xml` reactor. These references are useful migration evidence, but they do not prove that the corresponding source files remain on the current default branch.
6. The monorepo also has a `.github/workflows/transport-domain.yml` workflow whose commands reference `transport/pom.xml`; the referenced source path is absent from the current tree. Do not copy this workflow into the target as-is.

## Architectural interpretation

The original ADR distinguishes Transportation from Inventory, Warehouse, and Fleet. Transportation owns shipment/consignment movement, carrier/service selection, stops, milestones, ETA, proof of delivery, freight settlement and claims. Fleet owns vehicles, drivers, fuel, maintenance, telematics and compliance. Inventory and Warehouse retain their respective stock and warehouse-execution invariants.

For the target repository, Logistics should own shipment, consignment, parcel movement, tracking, transport orchestration, delivery evidence references, returns, and logistics exceptions. It should integrate with Supply Chain for stock/warehouse/fulfillment, Mobility for driver/vehicle/trip execution, CRM for party/customer references, Finance for financial postings, Document for evidence artifacts, and shared Numou workflow/security/foundation contracts.

## What is not verified

- Exact historical source commit and branch containing the last `logistics/` module.
- Whether the historical Courier and Transport source has already been moved into another capability repository.
- Exact Maven module list, package names, parent/BOM versions, Java/Quarkus baseline, migrations, and API/event compatibility.
- Whether historical M53–M55 implementation code is present in a different branch or repository.

## Required next action

Locate the last source-bearing commit/branch or the already-extracted Courier/Transport repository and compare it with the architecture documents. Then migrate source with history/compatibility preserved, reconcile dependencies against current published Numou artifacts, and establish a clean Maven build. Until then, do not generate replacement domain code that could duplicate or contradict the existing Courier implementation.
