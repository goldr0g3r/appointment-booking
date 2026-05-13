# ADR-014: UPI Intent / UPI QR / Cards for Autopay (UPI Collect deprecated 2026-02-28)

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: payments, india, upi, razorpay, recurring
- **Phase**: Phase 12 (payment-service) + Phase 13 (deposit-service)

## Context

Razorpay announced (effective **2026-02-28**) that **UPI Collect flow is deprecated for new UPI Autopay registrations**. New mandates must use UPI Intent (in-app payment app launch) or UPI QR. Existing mandates continue to work; exceptions exist for MCC 6012 + 6211 (banking) merchants.

This affects:

- **Deposit collection** (Phase 13) — if business uses subscription-style deposit (e.g., "₹500 deposit at every booking with saved mandate") → must use UPI Intent/QR.
- **Recurring packages** (Phase 10/11) — if package is paid as a subscription rather than upfront → must use UPI Intent/QR.

## Decision

Payment-service supports three UPI methods for v1:

- **UPI Intent** — app launches Paytm/PhonePe/GPay directly (best mobile UX).
- **UPI QR** — QR scan from any UPI app (best for laptop checkout).
- **Cards** — Visa/Mastercard/Rupay (fallback for international cards).

**UPI Collect is NOT supported** for Autopay registrations — code path explicitly throws if called.

For our chosen recurring model (upfront package payment per ADR-011), this is a non-issue — we charge once at package purchase, no Autopay mandate needed. The constraint applies only if we add "deposit at every booking with saved mandate" in v1.1.

## Consequences

### Positive

- Compliant with Razorpay's deprecation timeline before it bites.
- UPI Intent is best mobile UX anyway.

### Negative / Trade-offs

- v1.1 "deposit-at-every-booking" feature must use UPI Intent/QR (slight friction vs Collect).
- Card fallback adds Razorpay 2-3% MDR vs UPI's <1%.

### Neutral

- Cards method always supported; not affected by UPI deprecation.

## Alternatives considered

- **Use UPI Collect until forced** — rejected: technical debt + forced migration risk.
- **Cards-only** — rejected: ignores 75% of Indian digital payment volume.

## Migration / rollback path

- If RBI/NPCI reverses the deprecation, re-enable UPI Collect — single config flag.

## References

- [Razorpay UPI deprecation notice](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction/) — retrieved 2026-05-13
- [Razorpay Subscriptions APIs](https://razorpay.com/docs/payments/subscriptions/apis/) — retrieved 2026-05-13
- [docs/research/phase-12-payment-service.md](../../research/phase-12-payment-service.md)
- Parent plan §7 (gotchas), §9 Phase 12
