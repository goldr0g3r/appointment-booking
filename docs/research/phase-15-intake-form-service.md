# Phase-15 Research Note — intake-form-service

**Phase:** 15
**Topic:** Vertical-specific Zod-validated intake forms; R2 photo upload; DPDP-compliant retention.
**Owner:** @goldr0g3r
**Status:** STUB.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 15

## 1. Goal

Ship `services/intake-form-service` providing:

- `intake.forms` (form definition stored as JSON Schema, versioned)
- `intake.responses` (form_id, appointment_id, answers, photos R2 URLs)
- 5 vertical seed forms:
  - **Dental** — medical history, allergies, current medications, X-ray consent
  - **Salon** — hair details (length, texture, previous chemical treatments) + reference photo upload
  - **Tutoring** — student grade, subjects, exam goals, parent contact, learning style
  - **Physio** — injury date, severity, prior treatment, photo of affected area (DPDP-sensitive)
  - **Consultants** — project brief free-text, budget range, timeline, attachments
- Photo upload via R2 presigned URL (≤200 KB, server-resized via `sharp` to max 1024px long edge)
- DPDP consent for `intake_storage` purpose checked before persistence
- Form versioning (immutable; new version = new form_id)

Tier-2 coverage (≥70%).

## 2. Citations

- Zod JSON Schema serialization
- Cloudflare R2 presigned URL pattern
- `sharp` image resize library version
- DPDP retention policy for sensitive health/photo data

## 3. Decisions to lock

- D-P15-1: Intake form JSON Schema is the source of truth; auto-generated UI in web-customer/mobile-customer.
- D-P15-2: Photos auto-deleted 90 days post-appointment unless flagged "retain for treatment records" (dental).
- D-P15-3: Intake responses encrypted at rest using Mongo CSFLE if available on M0 (verify); otherwise envelope-encrypt via `@repo/utils`.
- D-P15-4: Form versioning is immutable; in-flight bookings use form version active at booking time.

## 4. Open questions

- Health-data classification under DPDP (likely "Sensitive Personal Data" per DPDP definitions) — confirm with legal at kickoff.
- Form-builder UI in admin (business creates custom intake) — deferred to v1.1.
- Multi-language intake forms — defer to v1.2.

## 5. Implementation checklist

- [ ] Research note expanded.
- [ ] `services/intake-form-service/` scaffolded.
- [ ] Schemas: forms, responses.
- [ ] 5 vertical seed forms.
- [ ] R2 presigned upload endpoint + `sharp` resize pipeline.
- [ ] DPDP `intake_storage` consent gate.
- [ ] Photo retention cron (90d default; per-form override).
- [ ] Tier-2 tests + Zod schema round-trip tests.
- [ ] Phase-acceptance PR.

## 6. Versions

DEFERRED.

## 7. Status

Stub.
