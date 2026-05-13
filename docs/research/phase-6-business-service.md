# Phase-6 Research Note — business-service

**Phase:** 6
**Topic:** Business profile, multi-location chains, hours, timezone, currency, GSTIN, brand assets.
**Owner:** @goldr0g3r
**Status:** STUB.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 6

## 1. Goal

Ship `services/business-service` providing:

- `business.profiles` (slug, legal name, GSTIN, timezone default Asia/Kolkata, currency default INR, working_hours per weekday, holidays)
- `business.locations` (multi-location chains; each location can override timezone/hours)
- `business.brand` (logo R2 URL, theme tokens, primary color)
- Slug uniqueness + reservation (case-insensitive)
- Mirror to Better Auth Organization (via outbox event from auth-service)

Tier-2 coverage (≥70% line).

## 2. Citations — to verify at kickoff

- GSTIN format spec — government source
- IST → Asia/Kolkata tzdb identifier confirmation
- Cloudflare R2 presigned URL upload pattern
- Image optimization library (sharp / squoosh)

## 3. Decisions to lock

- D-P6-1: Slug format — kebab-case, 3-30 chars, reserved words list (book, admin, api, www, etc.).
- D-P6-2: Multi-location is supported in data model but admin UI exposes it only behind feature flag `business.multi_location` (v1.1 polish).
- D-P6-3: Logo upload via R2 presigned URL; server-side resize to 256×256 (logo) + 1024×512 (banner).

## 4. Open questions

- Subdomain reservation: pre-reserve common business names? Or first-come?
- GSTIN validation: just format regex, or hit GST portal for validity check? (Defer to v1.1; format-only for v1.)
- Holiday calendar: per-business custom, or seed national India holidays?

## 5. Implementation checklist

- [ ] Research note expanded.
- [ ] `services/business-service/` scaffolded.
- [ ] Schemas: profiles, locations, brand.
- [ ] Slug-reservation logic (atomic).
- [ ] R2 presigned URL endpoint + signed upload.
- [ ] Outbox subscriber for `auth.organization.created.v1` → create profile.
- [ ] Tier-2 tests (≥70% line).
- [ ] Phase-acceptance PR.

## 6. Versions

DEFERRED.

## 7. Status

Stub.
