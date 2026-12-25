# Courier PostgreSQL schema history

This directory preserves the historical Courier PostgreSQL migration chain recovered from the
Numou monorepo at commit `12ce98aff7cc3f86e1263de1697cb9733a243e57`.

## Scope

- `src/main/resources/db/migration` contains the original ordered Flyway migrations V1–V27.
- Migration filenames and SQL bodies are preserved; do not renumber, rewrite, squash, or reuse
  these versions.
- The chain covers hubs, shipment and parcel foundations, tracking and custody, hub transfers,
  dispatch and proof of delivery, operational outbox, commercial/network configuration, pickup,
  dispatch waves, containers and seals, scan operations, discrepancy handling, POD evidence,
  delivery completion, outbox publication/audit, and shipment-booking idempotency.

## Extraction status

This is a source-recovery step, not a claim that the standalone adapter is buildable. The original
adapter POM still inherits from the former monorepo parent and references dependency coordinates
whose publication/source-of-truth must be verified before a standalone Maven reactor is introduced.
The JDBC adapter classes and their integration tests are being recovered and reconciled separately.

Before enabling this migration chain in a deployed database, verify the target schema ownership,
Flyway baseline, and whether any of these migrations have already been applied. Never replay this
chain against an existing database without checking its Flyway schema history.
