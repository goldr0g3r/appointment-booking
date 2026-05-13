# Phase-12 Research Note — payment-service

**Phase:** 12
**Topic:** Razorpay integration; UPI Intent / UPI QR / Cards; webhook signature verification; idempotency; refund flow. **UPI Collect Autopay deprecated 2026-02-28.**
**Owner:** @goldr0g3r
**Status:** STUB.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 12

## 1. Goal

Ship `services/payment-service` as **Tier-1 revenue-path** providing:

- Razorpay client wrapper with idempotency keys on every order create
- `POST /orders` (Zod-validated; idempotency-keyed)
- Webhook receiver `/webhooks/razorpay` with HMAC signature verification per Razorpay spec
- Three UPI methods: **UPI Intent** (in-app launch), **UPI QR** (scan), and **Cards** (Visa/MC/Rupay)
- **UPI Collect explicitly rejected** for Autopay registrations (deprecation 2026-02-28; see [ADR-014](../architecture/decisions/ADR-014-upi-collect-deprecation.md))
- Refund flow with `razorpay_payment_id` as idempotency key
- Collections: `payment.intents`, `payment.transactions`, `payment.refunds`, `payment.webhook_events` (for idempotent webhook processing)
- Razorpay Route support for platform-as-merchant-of-record + per-business splits

Tier-1 coverage. Happy + signature-mismatch + duplicate-webhook + refund-after-capture tests.

## 2. Citations

Carries Phase 0 Razorpay Subscriptions, UPI Autopay deprecation, Recurring Payments docs. Additional at kickoff:

- Razorpay webhook signature verification algorithm (HMAC-SHA256 of body with webhook secret)
- Razorpay Route API
- Razorpay refund API + partial-refund support
- PCI-DSS scope notes (we never touch card numbers; Razorpay handles UI)

## 3. Decisions to lock

(carry forward from parent plan + ADR-014)

- D-P12-1: Razorpay Route mode (platform is merchant of record; commission per transaction; business is sub-account).
- D-P12-2: Webhook secret rotated quarterly via runbook `docs/runbooks/going-to-production.md`.
- D-P12-3: Idempotency key for orders = `appointment:{appointmentId}:create`.
- D-P12-4: Idempotency key for refunds = `razorpay_payment_id`.
- D-P12-5: Webhook events stored in `payment.webhook_events` with unique index on `event.id` for at-most-once processing.

## 4. Open questions

- Razorpay Route activation: requires platform business KYC (~5-10 days). Trigger at PR-3 of Phase 0 so it's ready by Phase 12.
- Currency support: INR-only v1; multi-currency post-revenue.
- Failed-payment retry policy: 3 retries over 24h, then auto-cancel appointment + free slot.
- Saved cards: Razorpay supports; UX trade-off vs PCI scope expansion — default no-save in v1.

## 5. Implementation checklist

- [ ] Research note expanded.
- [ ] Razorpay client + webhook secret in env schema.
- [ ] `services/payment-service/` scaffolded.
- [ ] Schemas: intents, transactions, refunds, webhook_events.
- [ ] Order create + webhook signature verify.
- [ ] Refund flow with idempotency.
- [ ] UPI Collect rejected at code path with clear error message.
- [ ] Razorpay Route integration (platform sub-account model).
- [ ] Tier-1 tests: happy + signature-mismatch + duplicate-webhook + refund-after-capture + UPI-Collect-rejected.
- [ ] Phase-acceptance PR.

## 6. Versions

DEFERRED.

## 7. Status

Stub.
