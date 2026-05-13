# Phase-7 Research Note — staff-service

**Phase:** 7
**Topic:** Staff invites, roles, working hours, time-off, skill→service mapping.
**Owner:** @goldr0g3r
**Status:** STUB.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 7

## 1. Goal

Ship `services/staff-service` providing:

- `staff.profiles` (linked to auth user via Better Auth org membership; role: owner / manager / practitioner / receptionist)
- `staff.working_hours` (per-staff weekly schedule overriding business hours)
- `staff.time_off` (vacations, breaks, sick days)
- `staff.skills` (which services they can deliver)
- `POST /staff/invite` (passkey enrollment link via WhatsApp Utility template)
- Cross-business staff support (one user, N business memberships)

Tier-2 coverage.

## 2. Citations

- Better Auth org member invitation flow
- WhatsApp Utility template format for invite link

## 3. Decisions to lock

- D-P7-1: Invite link TTL 72h; resend allowed; rate-limit 3 invites/staff/24h.
- D-P7-2: Time-off granularity = 15min blocks (matches default slot grid).
- D-P7-3: Skill→service mapping is many-to-many; staff with zero skills cannot be booked.

## 4. Open questions

- Receptionist role — what permissions exactly? (Read appointments, edit walk-ins, no payouts access?)
- Time-off approval workflow — manager approves staff time-off? Or self-service?
- Staff bio / headshot — required for customer-facing booking page or optional?

## 5. Implementation checklist

- [ ] Research note expanded.
- [ ] `services/staff-service/` scaffolded.
- [ ] Schemas: profiles, working_hours, time_off, skills.
- [ ] Invite link generation + WhatsApp send via outbox event to notification-service.
- [ ] Atlas Search index 3/3 on `staff.profiles`.
- [ ] Tier-2 tests.
- [ ] Phase-acceptance PR.

## 6. Versions

DEFERRED.

## 7. Status

Stub.
