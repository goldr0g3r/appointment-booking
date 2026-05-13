# Phase-14 Research Note — notification-service

**Phase:** 14
**Topic:** MSG91 WhatsApp + SMS (Utility category for reminders), Resend email, Expo Push, QStash reminder scheduling, MessagingProviderPort.
**Owner:** @goldr0g3r
**Status:** STUB.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 14

## 1. Goal

Ship `services/notification-service` as **Tier-1** providing:

- `MessagingProviderPort` interface in `@repo/utils` (per [ADR-008](../architecture/decisions/ADR-008-messaging-provider-port.md))
- MSG91 adapter (v1) — WhatsApp + SMS
- Meta Cloud direct adapter (v1.1 trigger: >10k utility msg/mo)
- Resend adapter (email)
- Expo Push adapter (mobile push, free)
- Reminder scheduling on `appointment.confirmed` → QStash T-24h + T-2h for customer; T-24h staff digest at staff timezone 19:00
- **Template-category discipline**: reminders use Utility ONLY (₹0.115/msg); Marketing reserved for promos behind feature flag
- DPDP consent gating per `dpdp-consent-discipline.mdc` (check `reminders_whatsapp` / `reminders_sms` / `reminders_email` per purpose before send)
- Opt-out keyword honoring (`STOP`) + suppression list
- Template management collection `notification.templates` with versioning

Tier-1 coverage. Happy + consent-withheld + opt-out + provider-down + retry + fallback tests.

## 2. Citations

Carries Phase 0 WhatsApp Cloud pricing, MSG91 SMS/WhatsApp pricing, DLT registration, Upstash QStash, Expo Push, MSG91 WhatsApp 2026 update. Additional at kickoff:

- MSG91 API SDK / OpenAPI spec
- Meta Cloud API SDK
- WhatsApp template approval workflow + Meta Business Manager screenshots
- DLT template format spec (TRAI) + sample registered templates

## 3. Decisions to lock

(carry forward from ADR-008)

- D-P14-1: Reminders are Utility category ONLY. Lint rule rejects PRs that send templates not registered as Utility for reminder code paths.
- D-P14-2: Opt-out keywords: `STOP`, `STOP ALL`, `UNSUBSCRIBE` (case-insensitive) → consent withdrawal cascade.
- D-P14-3: Suppression list lookup before EVERY send.
- D-P14-4: T-24h cron at hour-of-day in business TZ; T-2h cron exact 2h before slot start.
- D-P14-5: Retry on 5xx: 3 attempts with exponential backoff; fallback channel (WhatsApp fail → SMS) gated by consent.

## 4. Open questions

- Marketing templates editable by business owner — model + UI deferred to v1.1.
- WhatsApp template approval lead time (Meta 5-10 days) — submit Utility templates in Phase 14 PR-1 (parallel to code).
- Reminder localization (Hindi + regional languages) — defer to v1.2.
- Customer can mute reminders without withdrawing consent? Add `notification.preferences` collection v1.

## 5. Implementation checklist

- [ ] Research note expanded.
- [ ] `MessagingProviderPort` in `@repo/utils`.
- [ ] MSG91 adapter (WhatsApp + SMS).
- [ ] Resend adapter (email).
- [ ] Expo Push adapter.
- [ ] `services/notification-service/` scaffolded with subscriber on `appointment.confirmed.v1`.
- [ ] QStash schedule helpers (T-24h, T-2h, T-24h staff digest).
- [ ] Template-category lint rule.
- [ ] Consent check before every send.
- [ ] Opt-out keyword handler.
- [ ] Suppression list lookup.
- [ ] DLT template registration (operational, not code).
- [ ] WhatsApp template submission (operational; 5-10d Meta lead time).
- [ ] Tier-1 tests: happy + consent-withheld + opt-out-stop + provider-5xx-retry + fallback-WA-to-SMS.
- [ ] Phase-acceptance PR.

## 6. Versions

DEFERRED.

## 7. Status

Stub.
