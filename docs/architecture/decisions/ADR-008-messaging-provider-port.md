# ADR-008: MSG91 BSP now, Meta direct in v1.1, behind MessagingProviderPort

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: notifications, whatsapp, sms, india, abstraction
- **Phase**: Phase 14 (notification-service)

## Context

WhatsApp Cloud is the primary reminder channel (≥90% open rate in India); SMS is the fallback (DLT-regulated, ₹0.13-0.25/msg). Two viable paths:

1. **Direct Meta Cloud API for WhatsApp + MSG91 for SMS** — zero WhatsApp markup, two integrations.
2. **MSG91 for both WhatsApp + SMS** — one integration, single dashboard for business owners, ~5-10% markup on WhatsApp at low volume (often free at scale due to MSG91 promo pricing).

WhatsApp pricing changed 2026-01-01: Marketing +10% to ₹0.8631; Utility ₹0.115; Service free in 24h window.

## Decision

Adopt **MSG91 as the single BSP for v1** (WhatsApp + SMS), behind a `MessagingProviderPort` interface in `@repo/utils` so we can swap channels independently. Switch WhatsApp to **Meta Cloud direct in v1.1** when monthly utility messages exceed 10k (markup becomes meaningful at scale).

DLT registration: complete Premium DLT (~₹6,500 one-time) at PR-2 of Phase 14.

Template category discipline (codified in `dpdp-consent-discipline.mdc` + a lint rule):

- Reminders (T-24h, T-2h) — **Utility category only** (₹0.115/msg).
- Promotional messages (rebook prompts, loyalty offers) — Marketing category, feature-flagged.
- Customer-initiated replies within 24h window — Service (free).

## Consequences

### Positive

- Fastest time-to-ship for v1 (single integration).
- DLT compliance handled by MSG91's onboarding.
- Single dashboard for business owners to view delivery status.
- Port abstraction means v1.1 swap is internal-only, no code churn outside notification-service.

### Negative / Trade-offs

- ~5-10% WhatsApp markup at low volume (rounding error at <10k msg/mo; significant at 50k+).
- MSG91 outage = both channels down (mitigated by Resend email fallback for critical reminders).

### Neutral

- MSG91 SMS pricing is competitive (₹0.13/msg at volume).

## Alternatives considered

- **Meta direct + MSG91 SMS from day 1** — rejected: ~3 days extra integration work + KYC with Meta directly is slower than MSG91 onboarding.
- **Twilio (international BSP)** — rejected: ~3x cost for Indian SMS.
- **Interakt / AiSensy (Indian BSPs with built-in template manager UI)** — rejected: 15% markup; non-tech-owner UX gain not worth the cost premium.

## Migration / rollback path

- v1.1 swap: add `MetaWhatsAppProvider` adapter implementing `MessagingProviderPort`; feature-flag per-business migration; deprecate MSG91 WhatsApp once 100% migrated. Estimated 1 phase-PR.

## References

- [WhatsApp Cloud pricing](https://developers.facebook.com/docs/whatsapp/pricing/) — retrieved 2026-05-13
- [MSG91 SMS pricing India](https://msg91.com/in/pricing/sms) — retrieved 2026-05-13
- [MSG91 WhatsApp pricing 2026](https://msg91.com/guide/whatsapp-pricing-update-2026-and-save-with-msg91) — retrieved 2026-05-13
- [MSG91 DLT registration](https://help.msg91.com/article/348-dlt-registration) — retrieved 2026-05-13
- [docs/research/phase-14-notification-service.md](../../research/phase-14-notification-service.md)
- Parent plan §9 Phase 14
