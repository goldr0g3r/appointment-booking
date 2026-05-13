# Phase-13 Research Note — deposit-service

**Phase:** 13
**Topic:** Deposit collection, refund SLA, no-show capture saga, per-business policy.
**Owner:** @goldr0g3r
**Status:** STUB.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 13

## 1. Goal

Ship `services/deposit-service` as **Tier-1** providing:

- `deposit.requirements` (per-business, per-service: kind + value + refundWindowHours + forfeitOnNoShow per [ADR-012](../architecture/decisions/ADR-012-deposit-policy.md))
- `deposit.collections` (linked to appointment + payment intent)
- **Saga: appointment.created → deposit required? → create payment intent → on captured → confirm appointment; on failed → release slot**
- **No-show capture**: T = `appointment.start + service.duration + 60min`; if status === 'no_show' → forfeit deposit; else → refund per SLA
- Refund flow uses payment-service refund API with `razorpay_payment_id` idempotency key

Tier-1 coverage. Happy + compensation (payment fails → slot released, no zombie appointment) tests.

## 2. Citations

(None new beyond Phase 12 Razorpay refund docs.)

## 3. Decisions to lock

(carry forward from parent plan + ADR-012)

- D-P13-1: Deposit kind = `'percent' | 'flat'`; platform defaults `percent 10` or `flat ₹500`.
- D-P13-2: Refund window default 24h; range 0-72h.
- D-P13-3: `forfeitOnNoShow` default true; configurable per-business.
- D-P13-4: Per-service override allowed (e.g., bridal salon with 50% deposit).
- D-P13-5: Compensation saga = idempotent; runs at most once per appointment.

## 4. Open questions

- Partial refund (e.g., business cancels for own reason mid-service) — UI for owner to issue arbitrary refund? Defer to v1.1.
- Deposit-as-credit (forfeit deposit becomes credit for next booking instead of cash forfeit) — defer to v2.
- Group bookings (multi-customer single deposit) — defer to v1.1.

## 5. Implementation checklist

- [ ] Research note expanded.
- [ ] `services/deposit-service/` scaffolded.
- [ ] Schemas: requirements, collections.
- [ ] Saga consumer on `appointment.created.v1` event.
- [ ] No-show capture cron via QStash (T+slot_end+60min).
- [ ] Refund saga with idempotency.
- [ ] Tier-1 tests: happy + payment-fails-compensate + no-show-forfeit + cancel-within-window-refund + cancel-after-window-forfeit.
- [ ] Phase-acceptance PR.

## 6. Versions

DEFERRED.

## 7. Status

Stub.
