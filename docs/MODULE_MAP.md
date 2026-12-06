# DELFINO Module Map

| Module | Initial responsibility | Phase 0 implementation |
|---|---|---|
| CORE | Identity references, organizations, counterparties, invoices and shared contracts | Domain contracts and synthetic fixtures |
| TRAMPILLERA UFI | Payment intent orchestration and provider adapters | Mock provider interface; no live credentials |
| LEDGER | Double-entry accounting and immutable journal | Ledger rules and unit tests |
| TREASURY | Liquidity and obligations visibility | Read-model specification; estimates clearly labelled |
| OPERATIONS | Approvals, exceptions and reconciliation | Workflow definitions and audit events |
| COMPLIANCE | Jurisdiction profiles and control evidence | Requirements register; no claim of compliance |
| ANALYTICS / JARVISER | Reporting and decision support | Read-only synthetic data and advisory outputs |

## Dependency direction

- CORE publishes stable identity and commercial-domain contracts.
- UFI depends on CORE contracts and publishes normalized payment events.
- LEDGER consumes validated financial events and owns journal posting.
- OPERATIONS coordinates approvals and reconciliation cases.
- TREASURY reads validated ledger and obligation projections.
- COMPLIANCE provides policy inputs and evidence requirements.
- ANALYTICS / JARVISER consumes read models only.

No module may write directly into another module's owned tables. Cross-module interaction uses application interfaces or versioned events.
