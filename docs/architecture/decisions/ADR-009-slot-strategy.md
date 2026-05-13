# ADR-009: On-the-fly slot computation with Redis 60s cache

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: appointment, performance, caching, free-tier
- **Phase**: Phase 10 (appointment-service)

## Context

Slot generation = the most-called read path in the system. Each customer landing on a service page triggers slot queries for the next N days (where N = 14-60 depending on UI).

Two strategies surveyed:

1. **Pre-computed** — store materialized slots in `appointment.slots`; cron regenerates on config change. Read-cheap (`find()`), write-expensive (regen on every staff hour edit cascades). Scales poorly with M businesses × N staff × 60 days × 30 slots/day = millions of docs eating Atlas M0's 512 MB.
2. **On-the-fly** — pure function `generateSlots()` per query; Redis 60s cache; invalidate on booking + config change. Read-cheap (cached); write-O(1) (no materialization).
3. **Hybrid** — pre-compute hot 14 days; on-the-fly for >14 days. Adds complexity for marginal benefit.

## Decision

Adopt **on-the-fly with Redis 60s cache**. Slot generator is a pure function in `services/appointment-service/src/slot/generate.ts`:

```text
generateSlots({ business, staff, service, dateRange, existingAppointments, timeOff, resource })
  → Slot[]
```

Cache key: `slots:{businessId}:{staffId}:{serviceId}:{yyyy-mm-dd}` (per-day granularity).

TTL: 60s.

Invalidation triggers (via outbox subscribers):

- `appointment.created.v1` / `appointment.cancelled.v1` → invalidate affected staff+date.
- `staff.working_hours.updated.v1` / `staff.time_off.added.v1` → invalidate affected staff (all future dates).
- `service.duration.updated.v1` → invalidate all staff for that service.
- `resource.availability.updated.v1` → invalidate all bookings using that resource.

Optional Redis lease (`SET slot:{compositeKey} NX PX 5000`) only triggered when slot-cache miss rate exceeds 30%/min (hot slot detection).

## Consequences

### Positive

- Atlas M0 storage burn stays at appointments-only (no slot materialization).
- Always-current — no stale-slot bugs from missed invalidations (TTL catches anything).
- Slot algorithm changes ship without data migration.
- Free-tier Redis (256 MB) holds ~50k cached date-slots = ample.

### Negative / Trade-offs

- Each cache miss is ~20-50 ms of CPU (mitigated by 60s cache + indexed `appointment.appointments` lookup).
- Concurrent booking on same slot needs atomic guard (covered by appointment-domain rule).
- Free-tier Upstash 500K cmds/mo → budget ~15K cmds/day; alert at 70%.

### Neutral

- Cache TTL tunable per business size; default 60s.

## Alternatives considered

- **Pre-computed slots** — rejected: storage burn + write amplification on staff config change.
- **Hybrid** — rejected: complexity not justified; both code paths must stay correct.
- **No cache (compute every time)** — rejected: 20-50ms × hundreds of customer queries = unacceptable p95.

## Migration / rollback path

- Swap to pre-computed: add `appointment.slots` collection + cron + invalidator; on-the-fly stays as fallback. Estimated 1 PR.
- Swap cache backend (Redis → Memcached) — port through `CachePort` in `@repo/utils`.

## References

- [docs/research/phase-10-appointment-service.md](../../research/phase-10-appointment-service.md) — full algorithm + concurrency tests
- [Slot algorithm reference (Slotflow docs)](https://docs.slotflow.dev/concepts/slot-computation) — retrieved 2026-05-13
- [Slot algorithm reference (OnSched docs)](https://docs.onsched.com/v3.0/docs/calculating-availability) — retrieved 2026-05-13
- [`appointment-domain.mdc`](../../../.cursor/rules/appointment-domain.mdc) (PR-2)
- Parent plan §7, §9 Phase 10
