# DELFINO NEAPOLITANO
## Enterprise Financial Operations Platform
### Enterprise Master Specification v1.0

**Product:** DELFINO NEAPOLITANO  
**Financial integration layer:** TRAMPILLERA — Universal Financial Interface (UFI)  
**Document status:** Baseline architecture specification  
**Version:** 1.0  
**Operating geography:** International target; country-by-country activation  
**Base jurisdiction:** Undetermined  
**Initial implementation mode:** Documentation, synthetic data, mock services and provider sandboxes only

---

## 1. Executive definition

DELFINO NEAPOLITANO is an enterprise financial-operations platform for coordinating the commercial and financial obligations of a multi-entity organization: its business units, employees, suppliers, customers and partners.

It connects commercial activity, contracts, invoices, payment collection, payouts, accounting records, budgeting, authority controls, reconciliation and reporting in one operational environment.

DELFINO is not inherently a bank, e-money issuer, wallet, custodian or payment institution. Unless and until an appropriately authorized legal structure is established, regulated movement of funds is performed by eligible external banks and payment service providers.

**Core proposition:** one corporate financial-operations control plane; multiple legal entities, banks, payment providers, currencies, jurisdictions and business lines.

## 2. Product principles

1. **Business context before money movement.** Every financial event must be linked to its commercial or operational reason.
2. **Money is not data.** A database entry, provider notification or forecast is not proof that funds are available or settled.
3. **Every transaction has a history.** Preserve provenance from originating contract or obligation through provider execution, accounting and reconciliation.
4. **Legal-entity separation.** Consolidated group visibility must never merge the legal books, ownership or obligations of separate entities.
5. **Provider independence.** Internal business workflows depend on stable adapter contracts, not a particular provider's API.
6. **Human authority over financial execution.** AI may analyze and recommend; authorization and execution remain subject to explicit policy and accountable human approval.
7. **Least privilege and separation of duties.** Technical administration does not automatically confer financial authority.
8. **Jurisdiction-aware operation.** Provider availability, legal roles, tax, payroll, privacy and compliance obligations are evaluated per country and entity.
9. **Incremental delivery.** Begin with a modular monolith and sandbox workflows; add infrastructure only when justified.
10. **Auditability by design.** Significant actions and state transitions are attributable, timestamped and traceable.

## 3. System context and end-to-end lifecycle

The platform coordinates the lifecycle:

`CUSTOMER / PROJECT → CONTRACT → INVOICE → PAYMENT INTENT → PROVIDER EVENT → LEDGER POSTING → RECONCILIATION`

For procurement and payouts:

`PURCHASE ORDER → SUPPLIER INVOICE → VERIFICATION → APPROVAL → PAYOUT REQUEST → PROVIDER EXECUTION → RECONCILIATION`

For staff compensation:

`EMPLOYMENT / SERVICE AGREEMENT → APPROVED COMPENSATION → LOCAL PAYROLL OR PAYOUT PROCESS → PROVIDER STATUS → RECONCILIATION`

The system must preserve the reason for every amount: payer/payee, contract, invoice, legal entity, project, cost center, currency, provider, fee, approval, settlement evidence and accounting treatment.

## 4. Enterprise architecture

### 4.1 Functional domains

| Domain | Responsibility |
|---|---|
| DELFINO CORE | Business entities, organization structure, counterparties, contracts, invoices, obligations, projects and workflow orchestration |
| TRAMPILLERA UFI | Provider-neutral payment orchestration, provider adapters, payment intents, payout requests and webhook normalization |
| TREASURY | Cash visibility, liquidity forecasting, obligations, reserves and currency positions |
| LEDGER | Double-entry accounting model, journal entries, accounting periods, reversals and financial posting controls |
| COMPLIANCE | Jurisdiction profiles, control requirements, screening integration points and evidence registers |
| OPERATIONS | Work queues, approvals, exceptions, operational cases and reconciliation workflow |
| IDENTITY & ACCESS | Authentication, organization membership, roles, scoped permissions and privileged access controls |
| ANALYTICS | Management reporting, operational metrics, financial projections and read models |
| JARVISER | Read-oriented AI assistance, document extraction, anomaly suggestions, explanations and report preparation |
| INTEGRATION & DATA INFRASTRUCTURE | API contracts, event bus, webhooks, audit, document storage and data warehouse interfaces |

### 4.2 Deployment strategy

Initial target: a **modular monolith** with explicit domain boundaries.

- One deployable backend and a web frontend.
- PostgreSQL as the primary relational store.
- Module-owned tables and application services.
- Versioned REST/OpenAPI contracts.
- Transactional outbox/inbox for reliable event publication and deduplication.
- Provider adapters isolated behind UFI interfaces.
- Object storage for controlled document retention.
- Separate local, test, provider-sandbox and production environments.
- Extract independent services only when measurable scale, availability, security or team boundaries justify it.

### 4.3 Dependency direction

- CORE owns shared business identities and commercial records.
- UFI consumes approved commercial obligations and publishes normalized provider events.
- LEDGER owns accounting postings and consumes validated financial domain events.
- OPERATIONS coordinates approvals, exceptions and reconciliation.
- TREASURY reads validated balances and obligation projections.
- COMPLIANCE supplies policy requirements and evidence status.
- ANALYTICS and JARVISER consume authorized read models; they do not mutate accounting records or execute payments.

No module may directly modify another module's owned tables.

## 5. DELFINO CORE

CORE is the central business domain and workflow orchestrator.

Responsibilities:
- legal entities, business units and organizational hierarchy;
- customers, suppliers, employees, contractors and partners;
- contracts, purchase orders, projects and cost centers;
- invoices, credit notes and commercial obligations;
- budget allocations and approval policies;
- unique identifiers and relationships between business objects;
- operation lifecycle and cross-module orchestration;
- unified history and traceability.

Every financial instruction must have an originating business object or an explicitly documented exception reason.

Canonical traceability chain:

`PROJECT → CONTRACT → INVOICE → PAYMENT INTENT → PROVIDER TRANSACTION → LEDGER ENTRY → RECONCILIATION`

## 6. TRAMPILLERA — Universal Financial Interface

UFI is the external financial integration and orchestration layer.

### 6.1 Inbound use cases

- Hosted card checkout through an eligible provider.
- Bank transfer instructions and incoming transfer status.
- Local payment methods where supported.
- Invoice payment links.
- Recurring collection mandates where legally and contractually supported.
- Corporate receivables and provider settlement notifications.

### 6.2 Outbound use cases

- Supplier and contractor payouts.
- Employee compensation disbursement coordination.
- Partner payments.
- Customer refunds.
- Project-related disbursements.
- Scheduled or recurring payouts where supported and authorized.

### 6.3 Provider adapter contract

Each provider adapter translates between DELFINO's canonical model and a provider's specific API.

Conceptual adapter operations:
- create payment intent;
- retrieve payment status;
- cancel or expire an eligible intent;
- create payout request;
- retrieve payout status;
- verify and normalize webhook;
- retrieve settlement or transaction report;
- retrieve fee and reconciliation data.

Provider-specific fields must remain inside the adapter boundary unless explicitly promoted into a versioned canonical extension.

Provider selection must consider legal entity, country, currency, payment method, transaction type, provider eligibility, cost, reliability and contractual restrictions. Do not promise automatic routing until the required provider data and policy controls exist.

### 6.4 Payment state and evidence

A payment intent, provider transaction, settlement and ledger posting are distinct objects and states. A provider's `succeeded` notification must not automatically be interpreted as bank settlement or unrestricted available cash.

UFI must support idempotency keys, signed webhook verification, replay protection, event deduplication, correlation IDs, retry policies and explicit exception queues.

### 6.5 Initial provider strategy

Provider names are intentionally unspecified. Selection follows jurisdiction and business-model decisions. First implementation uses mock adapters and synthetic events; subsequent integrations use official provider sandboxes.

## 7. TREASURY

TREASURY provides a consolidated but legally separated view of liquidity and obligations.

Capabilities:
- connected-account balance snapshots, with source and timestamp;
- expected receivables and payables;
- scheduled and approved disbursements;
- reserves and restricted amounts;
- liquidity forecasts and cash-flow scenarios;
- currency exposure and conversion records;
- receivables and payables aging;
- entity-level and group-level reporting.

Every amount must be labelled as one of:
- **Bank/provider-reported balance** — source and as-of timestamp required.
- **Settled/available funds** — only where the source explicitly supports this meaning.
- **Pending incoming/outgoing** — not yet settled.
- **Reserved/restricted** — unavailable for general use under the applicable rule.
- **Forecast/projected** — model output, never represented as actual cash.
- **Internal allocation** — management designation, not a separate bank balance.

Group consolidation is a reporting view. It does not imply that one legal entity may use another entity's funds.

## 8. LEDGER

LEDGER is the accounting integrity layer.

Requirements:
- double-entry journal model;
- debit/credit balancing per currency;
- immutable posted entries;
- corrections through reversal or adjustment entries;
- accounting period controls and close procedures;
- chart of accounts per legal entity or accounting policy;
- dimensions for project, department, cost center and counterparty;
- explicit provider fees, FX differences and refunds;
- reconciliation links to provider and bank evidence;
- export interfaces for local accounting systems.

Money representation:
- integer minor units plus ISO 4217 currency code;
- no binary floating-point arithmetic for monetary amounts;
- FX conversion records require source, rate, timestamp, base/quote currencies and applicable approval context.

A provider event is not automatically a journal entry. Posting rules must validate event type, business context, entity, currency, accounting period and evidence state.

## 9. BUSINESS & ORGANIZATION MANAGEMENT

The platform supports multiple independent legal entities under a common group control plane.

Illustrative entities:
- DELFINO EUROPE
- DELFINO INTERNATIONAL
- DELFINO TECHNOLOGY
- DELFINO MEDIA

These are conceptual examples, not claims of registered companies.

Each legal entity has its own:
- registration and jurisdiction profile;
- accounting books and tax parameters;
- bank and provider relationships;
- contracts and counterparties;
- currencies and permitted transaction types;
- budgets, limits and approval policies;
- user access scopes and financial reports.

Group management can consolidate authorized reporting while preserving entity-level segregation, intercompany accounting and transfer-pricing/tax requirements as applicable.

## 10. PROCUREMENT, PAYABLES & PAYROLL COORDINATION

### 10.1 Supplier lifecycle

`SUPPLIER ONBOARDING → CONTRACT / PURCHASE ORDER → INVOICE → VALIDATION → APPROVAL → PAYOUT → RECONCILIATION`

Supplier profiles may include legal identity, country, verified payment instructions, contracts, tax documentation status, invoice history, payment terms and risk/control evidence. Access to sensitive beneficiary data must be restricted and audited.

### 10.2 Employee and contractor lifecycle

Profiles connect organization membership, department, role, contract type, approved compensation, reimbursements and payment status.

Management accounting for compensation is distinct from legally compliant payroll calculation and filing. Local payroll providers or qualified local systems may be required. DELFINO coordinates approved instructions and records outcomes; it does not assume one global payroll rule.

## 11. COMPLIANCE & RISK CONTROL

The compliance domain is a control framework and evidence register, not a claim that software alone establishes legal compliance.

Controls include:
- jurisdiction and legal-entity profiles;
- provider and service eligibility records;
- responsibility mapping for KYC/AML and sanctions screening;
- privacy, retention and data residency requirements;
- tax and payroll responsibility mapping;
- transaction limits and risk policies;
- duplicate and unusual-activity indicators;
- approval and evidence requirements;
- incident and exception records.

Regulated responsibilities must be allocated contractually and legally between DELFINO's operating entity, customers, banks, payment providers and other parties.

## 12. IDENTITY, AUTHORIZATION & AUDIT

Authentication:
- OIDC-compatible identity integration;
- MFA for privileged and financial roles;
- session and device controls appropriate to risk.

Authorization:
- RBAC for role capabilities;
- ABAC/context checks for legal entity, department, amount, currency, transaction type, beneficiary and risk level;
- least privilege and time-bounded privileged access where feasible.

Separation of duties:
- creator and approver must be different actors for configured high-risk operations;
- approval binds to exact amount, currency, beneficiary, entity, provider route and policy version;
- material changes invalidate approval;
- system administrator has no automatic right to approve or execute financial operations.

Audit:
- append-only business and security audit events;
- actor, action, target, reason, timestamp, source and correlation ID;
- permission changes and emergency overrides recorded;
- exportable evidence for authorized auditors.

## 13. OPERATIONS CENTER

The central operations workspace provides:
- incoming and outgoing transaction queues;
- pending approvals;
- provider exceptions and webhook failures;
- unmatched bank/provider transactions;
- reconciliation cases;
- invoice and obligation aging;
- integration health and service status;
- entity-level and consolidated operational views;
- controlled reporting and export.

Dashboard values must identify whether they are synthetic, estimated, provider-reported or ledger-derived. Demonstration figures must never be presented as live financial data.

## 14. PORTALS

### Customer Payment Portal
Invoice access, hosted checkout handoff, payment status, receipts and support context. Sensitive payment credentials should be collected by the eligible provider's hosted components where possible.

### Staff & Supplier Portal
Role-scoped access to relevant invoices, remittances, approved compensation or supplier payment status, documents and requests.

### Corporate Finance Portal
Entity-scoped treasury views, invoices, payment instructions, approvals, reconciliation and reporting.

### Platform Administration
Configuration, integration health, access administration and audit. Technical administration is separated from financial authority.

## 15. ANALYTICS & JARVISER

Analytics provides financial and operational read models:
- cash flow and liquidity forecasts;
- project profitability and cost allocation;
- provider fees and performance;
- receivables/payables aging;
- approval latency and exception rates;
- reconciliation completeness;
- budget variance and scenario analysis.

JARVISER may:
- extract invoice fields and document metadata;
- suggest invoice-to-payment matches;
- flag possible duplicates or anomalies;
- summarize provider exceptions;
- prepare forecasts and reports;
- explain data lineage and assumptions;
- recommend routing options based on approved policy inputs.

JARVISER is advisory by default. It cannot independently approve, release, amend or execute financial transactions. AI outputs must be labelled, attributable to source data and reviewable by an authorized person.

## 16. DATA MODEL — CORE OBJECTS

Initial canonical entities:
- Organization
- LegalEntity
- BusinessUnit
- User
- Membership
- Role
- Permission
- Counterparty
- Beneficiary
- Contract
- Project
- CostCenter
- PurchaseOrder
- Invoice
- CreditNote
- Obligation
- Budget
- PaymentIntent
- PayoutRequest
- Provider
- ProviderAccount
- ProviderTransaction
- ProviderEvent
- Settlement
- Fee
- LedgerAccount
- JournalEntry
- JournalLine
- Approval
- Policy
- ReconciliationCase
- BankStatement
- Document
- AuditEvent
- FXRate
- JurisdictionProfile

All entities use stable opaque IDs. Financial records must carry legal-entity ownership and currency where relevant. Cross-entity operations require explicit intercompany treatment; no implicit pooling.

## 17. CANONICAL EVENT ENVELOPE

Every internal event should include:
- `event_id`
- `event_type`
- `schema_version`
- `occurred_at`
- `recorded_at`
- `organization_id`
- `legal_entity_id`, where applicable
- `aggregate_type`
- `aggregate_id`
- `correlation_id`
- `causation_id`
- `actor_id` or system identity
- `payload`

Never place credentials, secrets, full card numbers, CVV, authentication tokens or unnecessary personal data in event payloads.

## 18. API & INTEGRATION STANDARDS

- REST APIs described with OpenAPI.
- Explicit API and event schema versioning.
- Authentication and authorization at every sensitive boundary.
- Idempotency keys for commands that can create financial side effects.
- Correlation IDs propagated across internal and provider calls.
- Webhook signatures verified against provider documentation.
- Retry with bounded backoff; dead-letter or exception queue after exhaustion.
- Provider payloads treated as untrusted input.
- Rate limiting, input validation and structured error contracts.
- Secrets managed outside source control.
- No provider-specific assumptions leaked into CORE or LEDGER.

## 19. SECURITY BASELINE

- TLS for network transport and encryption for sensitive stored data.
- Managed secret storage; no API keys or production credentials in Git.
- Environment separation and distinct provider credentials.
- MFA and least privilege.
- Dual control for high-risk payouts and configuration changes.
- Secure webhook verification and replay prevention.
- Audit integrity and restricted audit access.
- Backup, restore and disaster-recovery procedures.
- Dependency and container scanning before production deployment.
- Incident response process and security contact ownership.
- Data minimization and retention policies per jurisdiction.

## 20. TECHNOLOGY TARGET

| Layer | Initial target |
|---|---|
| Frontend | React + TypeScript |
| Backend | TypeScript / Node.js |
| API | REST + OpenAPI |
| Database | PostgreSQL |
| Events | Transactional outbox initially; queue/event broker when needed |
| Identity | OIDC + MFA-capable provider |
| Authorization | RBAC + contextual ABAC |
| Documents | S3-compatible object storage abstraction |
| Analytics | SQL read models; warehouse later if justified |
| Observability | OpenTelemetry-compatible traces, metrics and logs |
| Deployment | Containers; simple low-cost hosting for prototype |
| Integrations | Provider adapter interfaces and sandbox implementations |

These are implementation targets, not a mandate to purchase paid services immediately.

## 21. IMPLEMENTATION ROADMAP

### Phase 1 — Foundation
- repository and documentation baseline;
- CORE domain contracts;
- synthetic organizations, users, counterparties and invoices;
- identity/role model;
- initial dashboard and navigation;
- mock UFI adapter;
- test-only ledger model.

### Phase 2 — Financial Operations
- invoices and obligations;
- payment intents and payout requests;
- approval workflows;
- double-entry ledger posting;
- reconciliation cases;
- treasury read models and reports.

### Phase 3 — Provider Sandbox
- select candidate providers after jurisdiction analysis;
- integrate official sandbox APIs;
- implement webhook verification and idempotency;
- simulate failures, refunds, disputes and delayed settlement;
- test provider reconciliation and accounting mappings.

### Phase 4 — Controlled Pilot
- determine legal entity and jurisdiction;
- obtain legal, tax, privacy and compliance review;
- confirm provider eligibility and contracts;
- complete security assessment and operational procedures;
- authorize narrowly scoped real-world pilot only after all gates pass.

### Phase 5 — Enterprise Expansion
- multi-region and multi-entity scale;
- additional providers and accounting systems;
- advanced treasury and analytics;
- JARVISER advisory capabilities;
- external customer, supplier and partner portals;
- assess SaaS or white-label commercialization separately.

## 22. ACCEPTANCE CRITERIA FOR PHASE 1

Phase 1 is accepted only when:
1. A synthetic organization and multiple legal entities can be represented without mixing their records.
2. Users have scoped roles and permissions.
3. A project, contract and invoice can be linked through stable IDs.
4. A mock payment intent can be created and moved through validated states.
5. Duplicate commands/events do not create duplicate financial effects.
6. A balanced test journal can be produced from an approved synthetic event.
7. Posted journal entries cannot be silently edited or deleted.
8. A dashboard clearly distinguishes mock, pending, settled, reserved and forecast values.
9. Every sensitive action generates an audit event.
10. No real funds, live provider credentials or production personal data are used.

## 23. OPEN DECISIONS

The following remain deliberately unresolved:
- first operating legal entity and base jurisdiction;
- initial countries of operation;
- initial currencies and payment corridors;
- provider selection and provider contracting model;
- local accounting and payroll integrations;
- data residency and retention requirements;
- whether the long-term product is internal-only, SaaS, white-label or a combination;
- production hosting and security operations budget.

No architecture document should silently turn these unknowns into assumptions.

## 24. NON-NEGOTIABLE FINANCIAL SAFETY GATES

**[CRITICAL]** No live payment execution before legal and provider authorization is confirmed for the specific entity, country, service and funds flow.

**[CRITICAL]** No client-money custody, pooling or safeguarding claim unless the legal structure and required authorizations explicitly permit it.

**[CRITICAL]** No payment execution based solely on an AI recommendation or an unverified webhook.

**[CRITICAL]** No cross-entity transfer or use of another entity's funds without documented legal basis, authorization and accounting treatment.

**[CRITICAL]** No production secrets, bank credentials, cardholder data or unnecessary personal data in source control.

---

## 25. GOVERNING STATEMENTS

**MONEY IS NOT DATA.** A record of money is not money itself.

**EVERY TRANSACTION HAS A HISTORY.** Every operation must be traceable from its commercial origin through execution, accounting and reconciliation.

**HUMAN AUTHORITY OVER FINANCIAL EXECUTION.** Automation supports accountable people; it does not erase their authority or responsibility.

**DELFINO manages financial operations. TRAMPILLERA connects to external financial infrastructure. JARVISER strengthens analysis. The authorized human remains accountable for decisions.**
