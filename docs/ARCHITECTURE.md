# DELFINO NEAPOLITANO — Architecture Baseline

**Version:** 0.1.0  
**Status:** Architecture baseline; sandbox and mock workflows only.

## 1. System boundary

DELFINO is a modular business and financial-operations orchestration platform. It coordinates records, approvals, provider interactions and reconciliation. Regulated movement of funds remains with eligible licensed banks and payment service providers.

DELFINO is not represented as a bank, wallet issuer, custodian, money transmitter or licensed payment institution.

## 2. Logical modules

| Module | Owns | Boundary |
|---|---|---|
| CORE | Organizations, users, counterparties, contracts, invoices, shared IDs | No provider secrets or ledger shortcuts |
| TRAMPILLERA UFI | Provider adapters, payment intents, webhook normalization | No custody of funds or raw card data |
| LEDGER | Accounts, journal entries, postings, reversals | No provider-specific business logic |
| TREASURY | Obligations, liquidity projections, cash-position views | No unverified balance represented as settled cash |
| OPERATIONS | Approval queues, exceptions, reconciliation cases | No silent financial-control overrides |
| COMPLIANCE | Jurisdiction profiles, control evidence, screening integration points | No unreviewed legal conclusions |
| ANALYTICS / JARVISER | Read models, reports, advisory signals | No autonomous approval or money movement |

## 3. Initial deployment shape

Start as a modular monolith with explicit domain boundaries: one deployable backend, one relational database, module-owned tables and application services, an asynchronous event/outbox pattern, isolated provider adapters, and separate sandbox/production configuration.

Extract services only when scaling, ownership or availability evidence justifies the operational cost.

## 4. Core transaction flow

1. CORE records a commercial obligation or customer invoice.
2. UFI creates a payment intent or payout request in a non-live environment.
3. Policy checks validate actor, role, limits, jurisdiction and required approvals.
4. An authorized human approves the action.
5. A provider adapter submits to a sandbox provider or mock.
6. Webhook intake verifies authenticity and deduplicates events.
7. LEDGER records accounting events only after validated domain transitions.
8. OPERATIONS reconciles provider events against statements and internal records.
9. TREASURY and ANALYTICS consume validated read models.

## 5. Reliability and integrity

- Use integer minor currency units plus ISO 4217 currency codes.
- Never use binary floating-point for monetary calculations.
- Every command and provider event has an idempotency key.
- Provider webhooks are signature-verified and replay-protected.
- Posted journal entries are immutable; corrections use reversals or adjusting entries.
- Use transactional outbox/inbox patterns for reliable delivery and deduplication.
- Store timestamps in UTC and retain source timezone context where relevant.
- Privileged actions record actor, scope, reason, timestamp and correlation ID.

## 6. Security baseline

- OIDC authentication, MFA and least-privilege authorization.
- RBAC plus contextual policy checks for sensitive actions.
- Dual control for configured high-risk operations.
- Secrets only in managed secret stores or environment variables.
- No production credentials, real customer data, card data or bank details in Git.
- Encrypt traffic and sensitive persisted data.
- Separate sandbox and production identities, credentials, databases and webhooks.
- Treat inbound provider payloads as untrusted until validated.

## 7. Phase 0 non-goals

No live payment processing; no custody or pooling of client funds; no autonomous AI approval; no assumption that one provider is available in every country; no assumption that a legal entity or jurisdiction has been selected.

## 8. Production decision gates

Document and approve the legal entity and jurisdiction; exact regulated role of each party; provider eligibility and contracts; KYC/AML, sanctions, tax, privacy and retention responsibilities; security review, incident response and reconciliation controls.
