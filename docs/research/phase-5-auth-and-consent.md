# Phase-5 Research Note — auth-service + DPDP consent module

**Phase:** 5
**Topic:** Better Auth 1.5 with phone OTP + passkey + organization plugin; DPDP Act 2023 consent registry + withdrawal + retention; NestJS adapter.
**Owner:** @goldr0g3r
**Status:** STUB — deep research happens at Phase 5 kickoff.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 5

## 1. Goal

Ship `services/auth-service` as a Nest library mounted by `apps/api-gateway` that provides:

- Phone OTP for customers (MSG91-backed; rate-limited 3/phone/hr · 5/IP/min · 10/device/day).
- Passkey (WebAuthn) for business owners/managers/staff.
- Organization plugin mapping business = org with member roles owner / manager / practitioner / receptionist.
- DPDP Act 2023 consent registry with granular per-purpose grants + withdrawal + retention cron.
- Data-subject-rights endpoints (`/dpdp/me/data`, `/dpdp/me/withdraw`, `/dpdp/me/delete`, `/dpdp/me/correct`).

Tier-1 coverage (≥85% line / ≥80% branch) per [`test-coverage.mdc`](../../.cursor/rules/test-coverage.mdc); saga happy + unhappy path tests.

## 2. Citations — to re-verify at phase kickoff

Inherited from Phase 0 (re-verify ≤14 days before phase start):

- Better Auth 1.5.0 release notes
- Better Auth Organization plugin
- Better Auth Passkey plugin
- @thallesp/nestjs-better-auth 2.6
- DPDP Act 2023 official text
- DPDP for appointment-booking workflows

Additional citations needed at phase kickoff:

- Better Auth Phone OTP plugin docs (verify latest signing/rotation patterns)
- SimpleWebAuthn server library (passkey backend)
- Better Auth Mongo adapter (storage layer)
- DPDP 2026 Rules — official Gazette publication (check for amendments)
- TRAI DLT template format for OTP SMS
- IRDA / RBI sectoral rules if applicable to any vertical (dental + tutoring likely out of scope)

## 3. Decisions to lock at phase kickoff

(carry forward from parent plan + ADR-003 / ADR-013)

- D-P5-1: OTP delivery via MSG91 (vs Better Auth Twilio adapter) for DLT compliance + cost.
- D-P5-2: Passkey enrollment for owners is REQUIRED (passkey-or-OTP); for staff, passkey is offered at invite but OTP fallback available.
- D-P5-3: Consent registry collection name = `auth.consent_registry`.
- D-P5-4: Retention grace = 30 days post-withdrawal before destructive deletion.

## 4. Open questions

- Better Auth org plugin: can roles be customized to our four (owner / manager / practitioner / receptionist) or are we constrained to admin/member? — confirm at kickoff.
- DPDP Section 9 (Significant Data Fiduciary) — does our user count or sectoral category trigger SDFI status? Likely not at <50k users, but document trigger conditions.
- Customer phone-change flow: how does Better Auth handle phone-as-identity rotation? Spec the migration path.
- Consent UI version-hash: how do we re-prompt users when policy text changes without breaking active sessions?

## 5. Implementation checklist

- [ ] Research note expanded with kickoff citations + decisions.
- [ ] `services/auth-service/` scaffolded via `pnpm dlx @nestjs/cli generate library auth-service`.
- [ ] Better Auth + plugins installed; versions pinned via `pnpm ls` paste.
- [ ] `auth.consent_registry` Mongoose schema in `@repo/database`.
- [ ] `ConsentPort` interface in `@repo/utils` + service implementation.
- [ ] DPDP data-subject-rights endpoints (4) implemented + Zod-validated.
- [ ] Rate-limit guards via Upstash (3/phone/hr, 5/IP/min, 10/device/day).
- [ ] Passkey registration + sign-in WebAuthn round-trip test (Tier-1).
- [ ] Phone OTP happy + rate-limit + expired-code tests (Tier-1).
- [ ] Consent grant + withdrawal + retention-cron tests (Tier-1).
- [ ] Saga test: customer withdraws → 30-day cron → data deletion across all collections (Tier-1 unhappy path).
- [ ] Phase-acceptance PR with `phase-acceptance` label → validated by `phase-acceptance-validator`.

## 6. Versions

DEFERRED to kickoff `pnpm ls --depth=0 --filter @repo/auth-service` output.

## 7. Status

Stub. Reopened + expanded at Phase 5 kickoff per `research-note-per-module.mdc`.
