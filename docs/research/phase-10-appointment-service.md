# Phase-10 Research Note — appointment-service

**Phase:** 10
**Topic:** On-the-fly slot engine, atomic booking, recurring packages (RRULE), walk-ins, waitlist, conflict detection.
**Owner:** @goldr0g3r
**Status:** STUB.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 10

## 1. Goal

Ship `services/appointment-service` as the **revenue-path Tier-1** service providing:

- `appointment.appointments` (CRUD + state machine: pending → confirmed → completed | cancelled | no_show; walk-in immediate)
- `appointment.recurring_packages` (RRULE, totalSessions, completedSessions, package price, refund-eligible balance)
- `appointment.waitlist` (customer + service + preferred-window)
- **Slot engine** (pure function, on-the-fly per [ADR-009](../architecture/decisions/ADR-009-slot-strategy.md))
- **Atomic single-slot reservation** with status-guard `findOneAndUpdate` per [`appointment-domain.mdc`](../../.cursor/rules/appointment-domain.mdc)
- **Conflict detection** against staff calendar + resource calendar
- **Walk-in** flow (owner/manager-only, no slot validation, conflict check still required)
- Outbox events: `appointment.created.v1`, `appointment.rescheduled.v1`, `appointment.cancelled.v1`, `appointment.completed.v1`, `appointment.no_show.v1`
- Atlas Search index 2/3 on `appointment.appointments` (date-range + business + staff queries for admin filters)

Tier-1 coverage (≥85% line / ≥80% branch). Saga happy + compensation tests required.

## 2. Citations

Carries Phase 0 #14-#17, #20-#21 (Slotflow, OnSched, OneUptime concurrent booking, Mongo atomic findOneAndUpdate). Additional at kickoff:

- RRULE library (`rrule.js` or `temporal-polyfill` RRULE helpers)
- Mongo aggregation pipeline for conflict detection (single pipeline returning conflicts in one round-trip)
- Best-practice retry-on-write-conflict pattern with Mongoose

## 3. Decisions to lock

(carry forward from parent plan + ADR-009 / ADR-011)

- D-P10-1: Slot grid step = `service.duration_min + service.buffer_min`.
- D-P10-2: Slot grid origin = business-local midnight (not server UTC, not customer-local).
- D-P10-3: Cache key namespace `slots:{businessId}:{staffId}:{serviceId}:{yyyy-mm-dd}`; TTL 60s.
- D-P10-4: Walk-in `appointment.bookingChannel = 'walk_in'`; appears in analytics with parity.
- D-P10-5: Waitlist auto-notifies first match when a same-service slot opens within ±60min of preferred window (configurable).

## 4. Open questions

- Concurrent booking on the SAME staff+slot from two channels (web + mobile-staff walk-in): atomic guard handles, but customer UX needs a graceful "slot just taken" error — finalize copy.
- Buffer rules: pre-buffer (e.g., 5min setup) vs post-buffer (e.g., 10min cleanup) — model as single `buffer_min` or split?
- Recurring package "skip a session" — counts toward `completedSessions` or refunds proportionally? Default skip-no-refund.
- Cancellation reasons taxonomy — free text or enum? Enum recommended for insights.

## 5. Implementation checklist

- [ ] Research note expanded with kickoff citations.
- [ ] `services/appointment-service/` scaffolded.
- [ ] Pure `generateSlots()` function with property-based tests (fast-check).
- [ ] Atomic `findOneAndUpdate` reserve flow with `{ session }` (sequential per `mongoose-transaction-discipline.mdc`).
- [ ] Outbox publish inside transaction (5 event types).
- [ ] Recurring package RRULE materialization + per-session reschedule.
- [ ] Walk-in endpoint with role guard.
- [ ] Waitlist + auto-notify cron (QStash).
- [ ] Conflict detection aggregation pipeline (staff + resource in one query).
- [ ] Atlas Search index 2/3.
- [ ] Tier-1 tests: happy + 50-concurrent-same-slot race (exactly 1 succeeds) + recurring package saga + walk-in conflict + cancellation refund saga + no-show forfeit saga.
- [ ] Phase-acceptance PR.

## 6. Versions

DEFERRED.

## 7. Status

Stub.
