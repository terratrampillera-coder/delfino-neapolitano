# DELFINO NEAPOLITANO

**International Financial Operations Platform**  
**TRAMPILLERA — Universal Financial Interface (UFI)**

> Human-controlled financial operations. Provider-neutral integration. Auditable records.

## Project status

**Stage:** Architecture / prototype  
**Deployment:** Demo and sandbox only  
**Jurisdiction:** Not yet determined  
**Geography:** International (subject to jurisdictional, licensing, sanctions and provider constraints)

DELFINO is being designed as an operational orchestration and accounting platform. It is not a bank, deposit-taking institution, wallet issuer, money transmitter, or licensed payment service provider.

Real movement of funds must be performed by appropriately licensed banks and payment providers under applicable agreements and law. Until the operating jurisdiction, legal role, and compliance obligations are established, integrations must remain in sandbox or mock mode.

## Product scope

- Accept and track customer payment intents through hosted checkout provided by an authorized payment provider.
- Coordinate supplier and employee payout requests through authorized providers.
- Maintain a double-entry ledger and immutable audit history.
- Reconcile internal records with provider and bank statements.
- Manage approvals, limits, exceptions, and operational permissions.
- Provide treasury visibility, cash-flow forecasts, and management analytics.

## Core modules

| Module | Responsibility |
|---|---|
| DELFINO CORE | Organizations, counterparties, contracts, invoices, payment intents, payout requests, policies and workflows |
| TRAMPILLERA UFI | Provider adapters, hosted checkout hand-off, webhook intake and normalized payment events |
| TREASURY | Balances, obligations, liquidity view and forecasts |
| LEDGER | Double-entry accounting, journal entries, reversals and audit trail |
| OPERATIONS | Approvals, exception handling and reconciliation |
| COMPLIANCE | Jurisdictional rules, KYC/AML and sanctions-control integration points |
| ANALYTICS / JARVISER | Reporting and decision support; no autonomous authority to move funds |

## Key design rules

1. **Provider neutrality:** business logic must not depend on one PSP or bank.
2. **Human authorization:** payouts require policy checks and explicit approval; high-risk actions should support dual control.
3. **No raw card data:** use provider-hosted checkout and tokenization. Do not store PAN or CVV.
4. **Idempotency:** every externally retried financial command and webhook must be safely deduplicated.
5. **Verified events:** validate provider webhook signatures and retain event provenance.
6. **Reconciliation:** provider success notifications are not a substitute for settlement and bank reconciliation.
7. **Ledger integrity:** posted journal entries are immutable; corrections use reversing or adjusting entries.
8. **Exact money representation:** store amounts as integer minor units with an ISO 4217 currency code; never use floating-point arithmetic for money.
9. **Least privilege:** enforce role- and attribute-based access, MFA, separation of duties, and auditable administration.
10. **Jurisdiction before production:** no live-money operation until legal classification, licensing, provider eligibility, tax, privacy, and compliance requirements are reviewed.

## Initial state models

### Payment intent

`DRAFT → PENDING_APPROVAL → READY_FOR_PROVIDER → PROVIDER_PENDING → SUCCEEDED | FAILED | EXPIRED | CANCELLED`

### Payout request

`DRAFT → POLICY_CHECK → AWAITING_APPROVAL → APPROVED → SUBMITTED → PROVIDER_PENDING → PAID | FAILED | REJECTED | CANCELLED`

State transitions must be validated by the domain layer and recorded in the audit log.

## Proposed technical baseline

- Frontend: React + TypeScript
- Backend: Node.js + TypeScript, REST API and OpenAPI contract
- Persistence: PostgreSQL
- Asynchronous processing: durable queue / event bus
- Identity: OIDC, MFA, RBAC + ABAC
- Operations: structured logs, metrics, tracing and alerting
- Delivery: containerized deployment with environment-specific configuration

Start as a **modular monolith** with clear domain boundaries. Extract services only when operational evidence justifies the added complexity.

## Repository roadmap

1. Architecture and domain model
2. Mock provider and sandbox payment lifecycle
3. Double-entry ledger and audit events
4. Payout approval workflow and segregation of duties
5. Provider adapter contract and webhook verification
6. Reconciliation and exception queue
7. Jurisdiction-specific compliance assessment
8. Controlled pilot with an eligible licensed provider

## Security and data policy

- Never commit API keys, provider secrets, credentials, real customer data, bank details, or production exports.
- Use synthetic fixtures in this public repository.
- Keep secrets in deployment secret stores or environment variables.
- Provide a safe `.env.example` containing placeholders only.
- Apply data minimization, retention controls, encryption in transit and at rest, and access logging.
- Treat AI output as advisory. JARVISER cannot approve or initiate money movement.

## Disclaimer

This repository describes a software architecture and prototype. It does not constitute legal, tax, accounting, investment, or regulatory advice, and does not establish authorization to provide regulated financial services. Production deployment requires jurisdiction-specific professional review and contracts with eligible providers.

---

**DELFINO NEAPOLITANO · TRAMPILLERA UFI**  
*Technology serves operations. People retain authority.*
