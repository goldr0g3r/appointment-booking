# Phase-9 Research Note — resource-service

**Phase:** 9
**Topic:** Chairs, rooms, equipment as bookable resources; service-to-resource bindings.
**Owner:** @goldr0g3r
**Status:** STUB.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 9

## 1. Goal

Ship `services/resource-service` providing:

- `resource.assets` (type: `chair | room | equipment`; name; location_id; capacity for shared resources like group rooms)
- `resource.bindings` — which services require which resource types (e.g., dental cleaning → 1 chair + 1 dental hygienist)
- `resource.availability` — recurring availability windows + maintenance time-off
- Conflict-aware availability check used by appointment-service slot engine
- Visualization in admin dashboard's custom resource-grid view (Phase 17)

Tier-2 coverage.

## 2. Citations

- (None new at kickoff; inherits Mongo aggregation patterns from Phase 3.)

## 3. Decisions to lock

- D-P9-1: Resource is location-scoped (one business with 2 branches has separate chair pools).
- D-P9-2: Equipment with capacity > 1 (e.g., shared MRI scanner with 2 slots) modeled via `capacity` field.
- D-P9-3: Maintenance time-off blocks resource AND any staff scheduled to that resource.

## 4. Open questions

- Cross-resource constraints — chair A only usable with stylist X? Skip in v1 (handle via skill mapping).
- Resource pricing differential (premium chair) — defer to v2.
- Resource preference order (customer wants window-seat chair) — defer to v1.1.

## 5. Implementation checklist

- [ ] Research note expanded.
- [ ] `services/resource-service/` scaffolded.
- [ ] Schemas: assets, bindings, availability.
- [ ] Availability check exported as service consumed by appointment-service.
- [ ] Outbox events for `resource.created.v1`, `resource.availability.updated.v1` (triggers slot cache invalidation).
- [ ] Tier-2 tests (≥70% line) including conflict detection.
- [ ] Phase-acceptance PR.

## 6. Versions

DEFERRED.

## 7. Status

Stub.
