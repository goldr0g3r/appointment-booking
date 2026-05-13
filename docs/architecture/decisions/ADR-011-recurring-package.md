# ADR-011: Recurring package — upfront booking with per-session reschedule

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: appointment, recurring, packages
- **Phase**: Phase 10 (appointment-service)

## Context

Two of our five verticals (physio + tutoring) depend on recurring sessions:

- Physio: 10-session injury rehab packages over 6 weeks.
- Tutoring: weekly 1-hour slots for 3-12 months.

Two models surveyed:

1. **Upfront**: book all N sessions at package purchase (one `recurring_package` doc + N child `appointment` docs with RRULE source).
2. **Auto-book weekly**: cron generates next week's session 7 days out; customer opts out per-session.

## Decision

Adopt **upfront booking** with per-session reschedule/cancel within the standard window.

Data model:

- `appointment.recurring_packages`: `{ businessId, customerId, serviceId, staffId?, rrule, totalSessions, completedSessions, packagePriceInr, depositInr, refundEligibleBalanceInr, status }`.
- `appointment.appointments` (child): `{ ..., parentPackageId, sessionIndex, parentRRule }` for each materialized occurrence.

Package payment + deposit collected up-front. Per-session reschedule allowed within `refundWindowHours` of session start. Per-session no-show forfeits proportional deposit (`depositInr / totalSessions`).

Codified in `appointment-domain.mdc`.

## Consequences

### Positive

- Customer commitment + cash flow front-loaded (good for clinic/tutor predictability).
- No "did the cron run?" risk — all sessions exist as concrete appointment docs.
- Calendar sync (Phase 11) sees real appointments, not virtual recurrences.

### Negative / Trade-offs

- Long packages (e.g., 12-month weekly tutoring = 52 appointment docs) bloat the appointments collection. Mitigated by archival cron at 60% Atlas usage.
- Customer can't easily "pause" a package (must cancel + rebook). Mitigated by `recurring_packages.status: 'paused'` flag deferred to v1.1.

### Neutral

- RRULE provides standard semantics; iCal export works natively.

## Alternatives considered

- **Auto-book weekly** — rejected: cron failure = customer churn; harder calendar sync; harder to display "package progress".
- **Virtual recurrences (no child docs)** — rejected: every UI query needs RRULE expansion; calendar sync becomes nightmare; cancellations need exception tables.

## Migration / rollback path

- Pause/resume feature (v1.1): add `status: 'paused'` + suspend reminders + freeze refund window; existing model accommodates.

## References

- [RFC 5545 RRULE](https://datatracker.ietf.org/doc/html/rfc5545) — retrieved 2026-05-13
- [docs/research/phase-10-appointment-service.md](../../research/phase-10-appointment-service.md)
- Parent plan §2 (defaults locked), §9 Phase 10
