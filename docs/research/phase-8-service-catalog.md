# Phase-8 Research Note — service-catalog-service

**Phase:** 8
**Topic:** Bookable services catalog, 5 vertical seed templates, iCal export helper.
**Owner:** @goldr0g3r
**Status:** STUB.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 8

## 1. Goal

Ship `services/service-catalog-service` providing:

- `catalog.services` (name, vertical, duration_min, buffer_min, price, required_resource_type, intake_form_id, depositPolicy override)
- 5 vertical seed sets in `src/seeds/{salons,dental,physio,tutoring,consultants}.ts`
- iCal export helper using `ical-generator` (used by Phase 10/16 customer "add to calendar")
- Atlas Search index for customer-facing fuzzy search (1 of 3 budget allocation)
- Category taxonomy + tagging
- Service archival (soft-delete) preserves historical appointments

Tier-2 coverage.

## 2. Citations

- ical-generator v10 RRULE + Temporal-aware (Phase 0 #18)
- RFC 5545 (iCal spec)
- Atlas Search index DSL for partial/fuzzy match

## 3. Decisions to lock

- D-P8-1: Service vertical is immutable post-creation (changing vertical breaks slot generation assumptions).
- D-P8-2: Seed templates are starting points; business owner edits per service after import.
- D-P8-3: Service min/max duration = 5min / 8h.
- D-P8-4: Buffer range = 0-120min.
- D-P8-5: Price stored in paise (₹×100) as int to avoid float drift.

## 4. Open questions

- Multi-currency support — defer to v2 (INR-only v1).
- Service pricing tiers (peak/off-peak) — defer to v1.1.
- Add-on services (e.g., scalp treatment with haircut) — defer to v1.1.

## 5. Implementation checklist

- [ ] Research note expanded.
- [ ] 5 vertical seed templates (per-vertical domain-expert review or competitor benchmark).
- [ ] `services/service-catalog-service/` scaffolded.
- [ ] iCal export helper `generateICal(appointment) → string`.
- [ ] Atlas Search index 1/3.
- [ ] Lint rule: seed templates conform to `ServiceTemplateV1` Zod schema.
- [ ] Tier-2 tests + iCal round-trip parser test.
- [ ] Phase-acceptance PR.

## 6. Versions

DEFERRED.

## 7. Status

Stub.
