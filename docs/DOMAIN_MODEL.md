# DELFINO — Initial Domain Model

**Version:** 0.1.0 · **Scope:** conceptual model for sandbox implementation.

## Shared identifiers

All domain objects use opaque stable IDs (UUID/ULID). IDs are never recycled. Cross-module references use IDs, not copied mutable business data.

## Core entities

- Organization — legal or operational participant.
- User — authenticated human identity.
- Membership — user's relationship to an organization and assigned roles.
- Counterparty — customer, supplier, contractor or other business party.
- Contract — commercial terms and effective dates.
- Invoice — amount owed, issuer, recipient, due date and lifecycle state.
- PaymentIntent — request to collect a specified amount through a provider.
- PayoutRequest — proposed disbursement to a verified beneficiary through an eligible provider.
- ProviderAccount — reference to external provider configuration; never store secrets in ordinary records.
- Approval — decision by an authorized actor under a named policy.
- LedgerAccount — accounting account within a ledger.
- JournalEntry — immutable balanced accounting record.
- ProviderEvent — normalized, deduplicated external event with provenance.
- ReconciliationCase — tracked difference between internal and external records.
- AuditEvent — append-only record of security- and business-significant actions.

## Money representation

Represent money as an integer amount_minor plus an ISO 4217 currency code. Never store monetary values as floating-point numbers. Currency conversion requires an explicit rate source, timestamp, rate, and approval/policy context.

## Payment intent lifecycle

DRAFT → PENDING_APPROVAL → READY_FOR_PROVIDER → PROVIDER_PENDING → SUCCEEDED | FAILED | EXPIRED | CANCELLED

Transitions are validated by the domain layer. A provider webhook cannot bypass authorization or domain validation.

## Payout request lifecycle

DRAFT → POLICY_CHECK → AWAITING_APPROVAL → APPROVED → SUBMITTED → PROVIDER_PENDING → PAID | FAILED | REJECTED | CANCELLED

Approval is bound to the exact amount, currency, beneficiary, provider route and relevant policy version. Material changes invalidate prior approval.

## Ledger invariants

1. Every posted journal entry balances: total debits equal total credits per currency.
2. Posted entries are immutable.
3. Corrections are new reversing or adjusting entries.
4. Draft entries are not reported as posted balances.
5. Provider notification is not equivalent to settlement.
6. Ledger posting rules are versioned and tested.

## Approval invariants

- The initiator cannot approve their own high-risk payout where separation of duties is required.
- Approval expires when material transaction attributes change.
- Limits are evaluated using organization, actor, currency and policy context.
- Emergency override requires a reason, elevated authorization and audit event.

## Event envelope

Every internal event should carry event_id, event_type, occurred_at, recorded_at, aggregate_type, aggregate_id, organization_id, correlation_id, causation_id, schema_version and payload.

Do not place secrets, full card numbers, CVV, authentication tokens or unnecessary personal data in events.
