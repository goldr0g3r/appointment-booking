# appointment-booking

Multi-staff and multi-resource appointment booking with deposit collection, automated WhatsApp/SMS reminders, and customer self-rebooking links. India-first, free-tier-first, mobile-and-web.

> **Status**: Phase 0 - detailed parent plan + 14 ADRs + 11 per-phase research notes + 3 stashed rule drafts authored 2026-05-13. PR-1 scaffolding pending. See [`.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md`](.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) for the live plan and [`docs/architecture/decisions/`](docs/architecture/decisions/) for the 14 ADRs.

## What this is

A reference-implementation freelance project: Appointment Booking Platform. Architectural template = [LotusGift v2](https://github.com/goldr0g3r/lotusgift) (corporate gifting reference build) and [restaurant-ordering](https://github.com/goldr0g3r/restaurant-ordering) (greenfield reference build): modular-monolith NestJS + Next.js + Expo, Zod-first APIs, Better-Auth, transport-agnostic Outbox event bus, tier-gated test coverage, WCAG 2.2 AA, free-tier-first hosting.

## Who it's for

Salon chain owners, dental practices, physios, tutoring academies + their customers booking time slots online, their staff seeing the daily calendar, and managers handling no-shows and reschedules.

## Domain

service businesses (salons, dental clinics, physiotherapy clinics, tutoring academies, consultants)

## Tech stack baseline (verified 2026-05-13 — see [`docs/research/phase-0-rules.md`](docs/research/phase-0-rules.md))

- **Backend**: NestJS 11.1.19 (modular monolith) + nestjs-zod 5.3.0 + Mongoose 9.6.1 + Better Auth 1.5 (org + phone-OTP + passkey plugins) + Kubb 3.8 (Zod v4) + @thallesp/nestjs-better-auth 2.6 + @camcima/nestjs-rfc9457 (RFC 9457 errors).
- **Web**: Next.js 16.2.4 (LTS to Oct 2027; Turbopack default) + React 19 + CSS Modules + Sass + Radix Primitives + TanStack Query v5 (HydrationBoundary + dehydrate pattern).
- **Mobile**: Expo SDK 54 (RN 0.81, React 19.1, New Architecture default) - customer app for booking + reschedule; staff app for daily schedule + check-in.
- **Calendar UI**: Schedule-X free tier (`@schedule-x/react` + `useNextCalendarApp` SSR hook) + custom resource-grid view on Radix/CSS Grid. iCal export via `ical-generator` (RRULE/Temporal-aware).
- **Time**: date-fns-tz + `@js-temporal/polyfill` (native Temporal deferred to v1.2 pending Safari support).
- **Data**: MongoDB Atlas M0 (Mumbai, 3 Atlas Search indexes allocated to appointments + services + staff) + Upstash Redis Free (256MB / 500K cmds/mo) + Cloudflare R2 (10 GB-mo + free egress).
- **Payments**: Razorpay (UPI Intent / UPI QR / Cards; **UPI Collect Autopay deprecated 2026-02-28**) + Razorpay Route (platform as merchant of record).
- **Notifications**: MSG91 (WhatsApp + SMS; DLT-registered) behind `MessagingProviderPort` → Meta Cloud direct in v1.1 + Resend (email) + Expo Push (free, 600/s/project).
- **Background jobs**: Upstash Workflow + QStash (cron + delayed; 500 msg/day free).
- **Calendar sync**: Google Calendar `watch` + `nextSyncToken` (7-day renewal) + Microsoft Graph `delta` + webhooks (3-day renewal).
- **Observability**: Sentry + Grafana Cloud + PostHog Cloud EU (consent-gated emission per DPDP).
- **Hosting**: Oracle Always Free A1.Flex (Mumbai, 4 OCPU + 24 GB ARM) + Vercel Hobby + Expo EAS.

### Compliance

- **India DPDP Act 2023** — consent registry, granular per-purpose grants, withdrawal cascade, retention cron, 4 data-subject-rights endpoints. Codified in `dpdp-consent-discipline.mdc` (stashed pending PR-2).
- **TRAI DLT** — registered SMS templates via MSG91 (~₹6,500 one-time).
- **WhatsApp template categories** — Utility-only for reminders (₹0.115/msg; Marketing ₹0.86/msg gated behind feature flag).

### Project-specific deltas

- **Multi-staff/multi-resource scheduling** (Calendly is single-user; this is salon-grade with N stylists or doctors).
- **Buffer time between appointments** (per service-type).
- **Deposit collection** via Razorpay for no-show protection (per-business configurable; default 10% or ₹500).
- **WhatsApp + SMS reminders** at T-24h and T-2h with rebook/cancel deep links.
- **Recurring sessions** (RRULE-based upfront package booking with per-session reschedule).
- **Walk-in capture** (owner-only, conflict-detection still enforced).
- **2-way calendar sync** (Google + Outlook in MVP).

Full per-phase detail in the [parent plan](.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) and 14 ADRs in [`docs/architecture/decisions/`](docs/architecture/decisions/).

## Quick start (after Phase 0 scaffolding lands)

```bash
pnpm install
docker compose -f infrastructure/docker/docker-compose.yml up -d
pnpm dev
pnpm test
pnpm e2e
```

## Plan + research

- **Parent plan (live)**: [`.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md`](.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md)
- **Stub plan (SUPERSEDED)**: [`.cursor/plans/appointment_booking_architecture_a7e8b3c5.plan.md`](.cursor/plans/appointment_booking_architecture_a7e8b3c5.plan.md)
- **ADRs (14)**: [`docs/architecture/decisions/`](docs/architecture/decisions/) — ADR-001..ADR-014 covering India launch, modular monolith, Better Auth, Mongoose 9, Zod-first, free-tier, Schedule-X, MSG91 BSP, slot strategy, Temporal polyfill, recurring packages, deposit policy, multi-tenant model, UPI Collect deprecation.
- **Rule drafts (3, pending PR-2 agent-mode application)**: [`docs/architecture/rule-drafts.md`](docs/architecture/rule-drafts.md) — `appointment-domain.mdc`, `mongoose-transaction-discipline.mdc`, `dpdp-consent-discipline.mdc`.
- **Research notes**: [`docs/research/`](docs/research/) — Phase 0 (full) + Phase 5-15 (stubs to be expanded at each phase kickoff).
- **Sibling templates**: [LotusGift v2](https://github.com/goldr0g3r/lotusgift) + [restaurant-ordering](https://github.com/goldr0g3r/restaurant-ordering).

## Contributing

Workflow follows the LotusGift v2 sub-plan + status-sync convention:
1. Draft sub-plan in `.cursor/plans/<todo-id>_*.plan.md`.
2. Deep research -> `docs/research/phase-<N>-*.md` with retrieval-dated citations.
3. Implementation PR following the parent plan's phase order.
4. Phase-acceptance PR closes the phase.

## License

MIT (pending - to be added in Phase 0 PR-3).