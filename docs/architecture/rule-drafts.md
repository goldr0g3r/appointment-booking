# Rule drafts (stashed for PR-2 agent-mode session)

These three `.mdc` rule files were drafted in the deep-research planning session on 2026-05-13 but could not be written to `.cursor/rules/` because plan mode only allows `.md` / canvas edits. They will be applied verbatim by an agent-mode session at PR-2 time, then this file deleted.

---

## 1. `.cursor/rules/appointment-domain.mdc`

```mdc
---
description: Slot-grid alignment, deposit refund SLA, recurring package model, walk-in handling, vertical templates
globs: services/appointment-service/**/*.ts,services/calendar-service/**/*.ts,services/service-catalog-service/**/*.ts,services/resource-service/**/*.ts,services/deposit-service/**/*.ts,packages/validators/src/appointment/**/*.ts
alwaysApply: false
---

# Appointment-Domain Discipline

Every booking-related collection, query, and write follows these invariants. Enforced by `appointment-domain.yml` CI lint + service-level integration tests.

## Slot grid

- Slots align to a local-time grid starting at business midnight: `step = service.duration_min + service.buffer_min`.
- Persist `start`/`end` as UTC `Date` but compute grid alignment in the business timezone via `date-fns-tz` (Temporal polyfill where available).
- Slot generation is **on-the-fly**, cached in Redis under `slots:{businessId}:{staffId}:{serviceId}:{yyyy-mm-dd}` with TTL 60s.
- Invalidate the cache on: appointment.created, appointment.cancelled, staff.working-hours changed, staff.time-off added, service.duration changed, resource.availability changed.

## Concurrency — atomic single-slot reservation

- Reserve via atomic `findOneAndUpdate` with a status guard inside a Mongoose transaction (Mongoose 9 sequential ops only — see `mongoose-transaction-discipline.mdc`).
- The conflict check + write are one operation. Never read availability in step 1 and write in step 2.
- Optional Redis lease (`SET slot:{compositeKey} NX PX 5000`) only for hot slots (>3 concurrent attempts/sec observed).

## Deposit + refund SLA

- Deposit is per-business configurable: `{ kind: 'percent' | 'flat', value: number, refundWindowHours: number }`. Platform defaults: `percent 10`, `refundWindowHours 24`.
- On cancellation: if `now < appointment.start - refundWindowHours` → full refund saga; else → forfeit.
- On no-show: `appointment.start + (service.duration + 60min) elapsed && status === 'no_show'` → forfeit.
- Refund saga must be idempotent — use `razorpay_payment_id` as the idempotency key.

## Recurring packages (ADR-011)

- Book all sessions up-front using `RRULE` (RFC 5545); persist canonical `RRULE` string + materialized child appointments.
- Per-session reschedule/cancel allowed within window; cancelling 1 session does NOT cancel the package.
- Package price is paid up-front; per-session forfeit on no-show reduces the refund-eligible balance.

## Walk-ins

- `POST /appointments/walk-in` is owner/manager-only (auth role check).
- Walk-ins skip slot validation but MUST pass conflict detection against staff calendar + resource calendar.
- Walk-ins still emit `appointment.created.v1` with `bookingChannel: 'walk_in'` for parity in analytics.

## Vertical templates

- `catalog.services.vertical` is one of: `salons | dental | physio | tutoring | consultants`.
- Each vertical has seed templates in `services/service-catalog-service/src/seeds/<vertical>.ts`.
- The `appointment-domain.yml` CI job lints that every seed conforms to the `ServiceTemplateV1` Zod schema in `@repo/validators`.

## Do

- Compute slots in the **business timezone**, not server timezone.
- Pass `{ session }` to every Mongoose write inside a transaction.
- Tag every outbox event with `bookingChannel` (`web | mobile_customer | mobile_staff | walk_in | rebook_link`).
- Use the `RRULE` library helpers in `packages/utils/src/rrule.ts` — never hand-parse recurrence strings.

## Don't

- Skip cache invalidation on staff config change — silent stale-slot offering is the failure mode.
- Use `Promise.all` to parallelize slot generation across staff inside a transaction (Mongoose 9 forbids).
- Bypass the conflict-detection aggregation for walk-ins.
- Hard-code refund window — read from `business.deposit.refundWindowHours`.

## Concrete example — atomic booking

(see Phase 10 research note for full snippet)

## References

- [docs/research/phase-10-appointment-service.md](../research/phase-10-appointment-service.md) — slot algorithm proof + concurrency tests.
- [docs/architecture/decisions/ADR-009-slot-strategy.md](decisions/ADR-009-slot-strategy.md)
- [docs/architecture/decisions/ADR-011-recurring-package.md](decisions/ADR-011-recurring-package.md)
- [docs/architecture/decisions/ADR-012-deposit-policy.md](decisions/ADR-012-deposit-policy.md)
- Parent plan §4 / §7 / §9 Phase 10.
```

---

## 2. `.cursor/rules/mongoose-transaction-discipline.mdc`

```mdc
---
description: Mongoose 9 transactions are sequential — no Promise.all/allSettled/race inside a transaction
globs: services/**/*.ts,packages/database/**/*.ts
alwaysApply: false
---

# Mongoose-9 Transaction Discipline

Per [Mongoose 9.6 docs](https://mongoosejs.com/docs/transactions.html): running operations in parallel inside a transaction is **undefined behavior**. `Promise.all`, `Promise.allSettled`, and `Promise.race` MUST NOT wrap operations that share a session. MongoDB Atlas serverless throws `Cannot pin multiple connections to the same session` when this rule is violated.

This rule is enforced by an ESLint rule in `packages/eslint-config/src/rules/no-parallel-in-transaction.ts` that flags `Promise.all([...])` calls inside any function whose AST contains `session.startTransaction()` or `withTransaction(`.

## Do

- Use `for...of` to iterate and `await` each write sequentially.
- Pass the same `session` to every Mongoose call inside the transaction.
- Use `connection.transaction(async (session) => { ... })` to get automatic commit/abort.
- If multiple independent writes share a transaction, accept the sequential cost — it's correctness, not performance.

## Don't

- `await Promise.all(items.map(i => Model.create([i], { session })))` — UB.
- Skip passing `session` — the write commits outside the transaction (silent dual-write).
- Use `Promise.race` to "first-wins" a transaction — UB.
- Open nested transactions on the same session — Mongo does not support.

## Concrete example

```ts
// ❌ FORBIDDEN
await this.db.connection.transaction(async (session) => {
  await Promise.all([
    this.deposits.create([{ ... }], { session }),
    this.payments.create([{ ... }], { session }),
  ]);
});

// ✅ REQUIRED — sequential
await this.db.connection.transaction(async (session) => {
  await this.deposits.create([{ ... }], { session });
  await this.payments.create([{ ... }], { session });
  await this.outbox.publish({ ... }, { session });
});
```

## References

- [Mongoose 9.6 Transactions docs](https://mongoosejs.com/docs/transactions.html) — retrieved 2026-05-13.
- [Mongoose issue #14603](https://github.com/Automattic/mongoose/issues/14603) — retrieved 2026-05-13.
- [docs/research/phase-3-database.md](../research/phase-3-database.md)
- Parent plan §7 (2026 gotchas).
```

---

## 3. `.cursor/rules/dpdp-consent-discipline.mdc`

```mdc
---
description: India DPDP Act 2023 — granular consent capture, registry, withdrawal, retention; ≤₹250 cr penalty
globs: services/auth-service/**/*.ts,services/notification-service/**/*.ts,services/review-service/**/*.ts,packages/analytics-sdk/**/*.ts,services/intake-form-service/**/*.ts
alwaysApply: false
---

# DPDP Consent Discipline

India's Digital Personal Data Protection Act 2023 ("DPDP") classifies every appointment-booking touchpoint as a Data Fiduciary obligation. Non-compliance penalty: up to ₹250 crore per violation. This rule binds every PII touchpoint to the consent-registry contract.

## Consent registry contract

- Every PII collection records a row in `auth.consent_registry` BEFORE the data is persisted in its destination collection:
  - `subjectId` (phone or userId)
  - `purpose` (one of `booking | reminders_whatsapp | reminders_sms | reminders_email | marketing | analytics | intake_storage`)
  - `grantedAt` (UTC)
  - `withdrawnAt` (nullable UTC)
  - `source` (`web_booking | mobile_booking | admin_console | walk_in_form | api`)
  - `version` (consent text version hash — bump on policy change → re-consent required)
- Consent is **granular per purpose** — granting `booking` does NOT grant `marketing`.

## Do

- Call `consentService.requireGranted(subjectId, purpose)` as the first line of any handler that touches PII.
- On withdrawal: schedule a 30-day grace job; after grace, delete subject data from all collections.
- Re-prompt consent when `version` changes.
- Log every consent grant/withdrawal as an outbox event for audit trail.
- Make withdrawal one-tap: WhatsApp template `STOP` keyword honored; in-app "Delete my data" button.

## Don't

- Send a reminder without checking `reminders_whatsapp` / `reminders_sms` / `reminders_email` consent for that purpose.
- Re-use `booking` consent for marketing — fresh consent required.
- Store Aadhaar or PAN unless legally required.
- Retain call recordings >90 days or transcripts >1 year by default.
- Emit PostHog/analytics events for users with `analytics` purpose withdrawn or never granted — `@repo/analytics-sdk` MUST gate emission.

## Concrete example

(see Phase 5 research note for full code snippets)

## Data-subject-rights endpoints (DPDP Section 11-14)

- `GET /dpdp/me/data` — return all PII held about subject.
- `POST /dpdp/me/withdraw` — withdraw consent for stated purposes.
- `POST /dpdp/me/delete` — full deletion request; 30-day grace.
- `POST /dpdp/me/correct` — corrections to PII.

## References

- [docs/research/phase-5-auth-and-consent.md](../research/phase-5-auth-and-consent.md)
- [docs/architecture/decisions/ADR-001-india-launch.md](decisions/ADR-001-india-launch.md)
- [docs/runbooks/dpdp-data-subject-rights.md](../runbooks/dpdp-data-subject-rights.md)
- Parent plan §7 + §9 Phase 5.
```

---

## How to apply these rules at PR-2

1. Switch to agent mode.
2. Create `.cursor/rules/appointment-domain.mdc` from section 1 above (drop the surrounding fenced block).
3. Create `.cursor/rules/mongoose-transaction-discipline.mdc` from section 2.
4. Create `.cursor/rules/dpdp-consent-discipline.mdc` from section 3.
5. Mirror each into `.github/instructions/<name>.instructions.md` for Copilot.
6. Delete this stash file.
