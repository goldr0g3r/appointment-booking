# ADR-007: Schedule-X free + custom resource grid for calendar UI

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: ui, calendar, free-tier
- **Phase**: Phase 17 (web-admin) + Phase 19 (mobile-staff)

## Context

Calendar UI is the centerpiece of three surfaces:

1. **web-admin** — staff day/week view, drag-to-reschedule, multi-staff overlay.
2. **web-customer** — slot picker (date + time grid).
3. **mobile-staff** — day view, swipe to next day.

Resource view (chairs/rooms as rows) needed for salons + dental clinics with multi-resource bookings.

Options surveyed (May 2026):

- **Schedule-X** (MIT, modern, active 2026, `useNextCalendarApp` SSR hook). Free tier covers day/week/month + RRULE; resource view is **paid Premium** (~$200/yr).
- **react-big-calendar** (MIT, mature, free). UX feels older; resource view via custom grid hack.
- **FullCalendar Premium** (license $480/yr per developer). Best resource UX but blows free-tier budget.
- **Build custom on Radix Primitives + CSS Grid** (free, max control, +3 phases).

## Decision

Use **`@schedule-x/react` + `@schedule-x/theme-default` (free tier)** for day/week/month views in web-admin and customer slot picker.

Build a **custom resource-grid view** (chairs/rooms as rows × time as columns) on top of `@repo/ui` primitives (Radix + CSS Grid) in Phase 17 PR-N. ~1 extra phase-PR vs Schedule-X Premium, but zero license cost and full control of the most product-differentiating view.

## Consequences

### Positive

- ₹0 license cost, MIT-licensed throughout.
- Schedule-X actively maintained; SSR hook is a first-class Next.js fit.
- Custom resource grid lets us optimize for the salon vertical's UX (chair color-coding, walk-in lane, etc.) without fighting a generic library.

### Negative / Trade-offs

- Extra ~1 phase-PR of work for the custom resource grid.
- We own the resource-grid code forever (vs Schedule-X's maintained version).

### Neutral

- If custom grid turns out painful, Schedule-X Premium is always available as a $200/yr buy-out.

## Alternatives considered

- **Schedule-X Premium** — rejected: license cost; resource view differentiating enough to want full control.
- **react-big-calendar** — rejected: UX feels dated; we want a modern feel for a launch in 2026.
- **FullCalendar Premium** — rejected: $480/yr per developer is excessive for a single-IC project.
- **Build entire calendar custom** — rejected: 3+ extra phases; not differentiating for day/week views.

## Migration / rollback path

- Swap Schedule-X for FullCalendar / react-big-calendar would touch ~5 components in web-admin + 3 in web-customer. Custom resource grid is component-isolated.

## References

- [Schedule-X React docs](https://schedule-x.dev/docs/calendar/react) — retrieved 2026-05-13
- [Schedule-X GitHub](https://github.com/schedule-x/schedule-x/) — retrieved 2026-05-13
- [docs/research/phase-17-web-admin.md](../../research/phase-17-web-admin.md) (future)
- Parent plan §2, §9 Phase 17, Phase 19
