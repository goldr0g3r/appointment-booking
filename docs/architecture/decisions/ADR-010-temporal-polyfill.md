# ADR-010: date-fns-tz + @js-temporal/polyfill (defer native Temporal to v1.2)

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: time, timezone, browser-support
- **Phase**: Phase 3 (`@repo/utils`)

## Context

Slot generation, recurring bookings, reminder scheduling, and calendar sync all depend on rock-solid timezone handling (`Asia/Kolkata` is default but Goa or NRI businesses may use other zones).

JavaScript timezone options as of 2026-05:

- **`Temporal` (ES2026)** — Stage 3, native. Firefox 139+ (May 2025), Chrome/Edge 144+ (Jan 2026). **Safari: NOT YET SUPPORTED**. India has ~30% iOS share on the customer side → Safari support matters.
- **`@js-temporal/polyfill`** — official polyfill, same API. ~70 KB gzipped.
- **`date-fns-tz`** — stable, mature, ~20 KB gzipped. No Temporal API.
- **`Luxon`** — stable, ~70 KB. No Temporal API.
- **`Moment.js`** — deprecated.

## Decision

Adopt a **two-tier strategy**:

1. **Default: `date-fns-tz`** for all client-side code (web + mobile) and most server code. Stable, smallest bundle, well-understood.
2. **Opt-in: `@js-temporal/polyfill`** in newer services where Temporal's correctness ergonomics are worth the bundle cost (slot engine in Phase 10; RRULE expansion in recurring packages).

Migrate to **native `Temporal` when Safari ≥18 has ≥90% adoption** in our user base (v1.2 ADR-010-rev-1).

Codify in `packages/utils/src/time.ts` — single import surface; switching libraries is one file.

## Consequences

### Positive

- No Safari breakage at launch.
- Newer services get correct timezone semantics (DST ambiguity, etc.) via Temporal.
- Single import surface = low switching cost.

### Negative / Trade-offs

- Two libraries in the bundle for code paths using Temporal (~+70 KB gzipped on those routes).
- Slight cognitive load: contributors need to know which to use where.

### Neutral

- Both libraries are widely used + stable.

## Alternatives considered

- **Pure native Temporal (no polyfill)** — rejected: Safari users break.
- **Pure date-fns-tz** — rejected: Temporal's correctness wins (DST disambiguation, calendar arithmetic) are worth the polyfill cost in the slot engine.
- **Luxon only** — rejected: not significantly better than date-fns-tz; no Temporal upgrade path.

## Migration / rollback path

- v1.2: when Safari ≥18 hits ≥90% of customer pageviews (track in PostHog), open ADR-010-rev-1; swap `@js-temporal/polyfill` for native `Temporal`; keep date-fns-tz for non-slot code.

## References

- [Temporal proposal](https://tc39.es/proposal-temporal/docs/) — retrieved 2026-05-13
- [Should You Replace Date() with Temporal Yet?](https://blog.openreplay.com/replace-date-temporal/) — retrieved 2026-05-13
- [MDN Temporal page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal) — retrieved 2026-05-13
- [date-fns-tz docs](https://github.com/marnusw/date-fns-tz) — retrieved 2026-05-13
- Parent plan §2, §9 Phase 3
