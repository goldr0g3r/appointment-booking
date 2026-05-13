# ADR-001: India-first launch (DPDP, GST, INR, MSG91, Razorpay)

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: india, compliance, payments, notifications, locale
- **Phase**: Phase 0 (foundation) — binds every downstream phase

## Context

The platform's pilot customer base is in India (salons, dental clinics, physios, tutoring, consultants). Three India-specific realities shape every architectural decision:

1. **Regulatory**: India's Digital Personal Data Protection Act (DPDP) 2023 + 2026 Rules require granular consent capture, withdrawal mechanisms, retention policies, and Data Fiduciary obligations. Penalty up to ₹250 crore per violation.
2. **Payments**: UPI is the dominant rail (~75% of digital payments). Razorpay is the de-facto SaaS-friendly aggregator; UPI Collect Autopay is being deprecated 2026-02-28 in favor of UPI Intent / UPI QR / Cards.
3. **Notifications**: SMS is regulated by DLT (Distributed Ledger Technology) registration; WhatsApp Cloud is the de-facto reminder channel with ~90% open rate. MSG91 is the dominant Indian BSP with no markup on Meta rates.

Currency must default to INR with GSTIN capture for businesses.

## Decision

Launch India-first. Adopt:

- **Regulatory layer**: DPDP consent registry + withdrawal + retention as a foundational module in Phase 5 (auth-service). All PII touchpoints gated by consent checks (codified by `dpdp-consent-discipline.mdc`).
- **Payments**: Razorpay (UPI Intent + UPI QR + Cards) as the sole payment provider for v1; ADR-014 documents UPI Collect deprecation handling.
- **Notifications**: MSG91 as the WhatsApp + SMS BSP for v1 behind a `MessagingProviderPort` abstraction (ADR-008); Resend for email; Expo Push for mobile.
- **Locale**: Default `currency: INR`, `timezone: Asia/Kolkata`, GSTIN field on business profile (validated by Zod regex `/^[0-9]{2}[A-Z]{5}[0-9]{4}[A-Z]{1}[A-Z0-9]{1}Z[A-Z0-9]{1}$/`).
- **Hosting region**: Atlas M0 in Mumbai (ap-south-1) + Oracle Always Free A1.Flex Mumbai + Vercel auto-region. PostHog Cloud EU (Indian users acceptable per DPDP since not transferred for processing outside India only if no SDPI flag triggered — confirm at Phase 5).

## Consequences

### Positive

- Compliance built in from day 1; no costly retrofit when scale attracts regulator attention.
- Lower latency for Indian users (Mumbai region for data + compute).
- Single SaaS rail for WhatsApp + SMS (operational simplicity).

### Negative / Trade-offs

- US/EU expansion will require a separate ADR + Stripe + Twilio adapters behind the existing ports.
- DPDP consent UX adds friction to every booking flow (mitigated by clear copy + sensible defaults).
- Razorpay Route fee (~2-3%) on every deposit transaction.

### Neutral

- Atlas M0 in Mumbai is the only free-tier choice for India today; not a real trade-off.

## Alternatives considered

- **US-first launch** — rejected: founder relationships + initial pilots are India-based.
- **Stripe (with India INR support)** — rejected: Stripe India is gradually expanding but Razorpay has deeper UPI native integration and faster KYC for SMB.
- **Twilio for SMS/WhatsApp** — rejected: ~3x cost vs MSG91 for Indian SMS; both BSPs charge Meta-set WhatsApp rates.
- **No DPDP layer until 50 customers** — rejected: retrofit risk + regulator-trigger risk outweighs the few engineering days saved.

## Migration / rollback path

- US/EU expansion: add Stripe + Twilio adapters behind `PaymentProviderPort` + `MessagingProviderPort` (already abstracted in ADRs 008, 014). Add timezone + currency switching to `business.profile`. Estimated effort: 2 phases.

## References

- [docs/research/phase-0-rules.md](../../research/phase-0-rules.md) — full citation set
- [DPDP Act 2023 official text](https://www.meity.gov.in/data-protection-framework) — retrieved 2026-05-13
- [Razorpay UPI deprecation notice](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction/) — retrieved 2026-05-13
- [MSG91 SMS pricing India](https://msg91.com/in/pricing/sms) — retrieved 2026-05-13
- Parent plan §1, §7
