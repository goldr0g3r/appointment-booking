# Phase-0 Research Note — Rules, Skills, Subagents, Foundational + Domain Stack

**Phase:** 0 (foundation)
**Topic:** Cursor rules, Copilot instructions, agent skills, subagents, verified-current foundational + appointment-domain dependencies.
**Owner:** @goldr0g3r
**Status:** Full note — replaces the 2026-05-13 stub. Inherits foundational citations from [restaurant-ordering/phase-0-rules.md](https://github.com/goldr0g3r/restaurant-ordering/blob/main/docs/research/phase-0-rules.md) (verified 2026-05-13, within 14-day window). Adds 18 project-specific appointment-domain citations researched 2026-05-13.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md)

## 1. Goal

Ship the persistent guidance layer (rules + ADRs + research notes + subagents) for the Appointment Booking Platform before any product code lands, and lock the foundational + domain-specific dependency choices with retrieval-dated citations per [`always-latest-docs.mdc`](../../.cursor/rules/always-latest-docs.mdc).

## 2. Citations

### 2a. Foundational — inherited

See [restaurant-ordering/phase-0-rules.md §2a](https://github.com/goldr0g3r/restaurant-ordering/blob/main/docs/research/phase-0-rules.md#2a) for 18 retrieval-dated foundational citations covering: Next.js, Expo SDK, Mongoose, Razorpay Payments Suite, WhatsApp Cloud API, Vercel Hobby, Cloudflare R2, Upstash Redis, Copilot custom instructions, nestjs-zod, Kubb, @thallesp/nestjs-better-auth, Better-Auth Organization plugin, PostHog Node SDK, Oracle Always Free, MongoDB Atlas M0, Atlas Search on M0, Cursor rule/agent/skill formats.

All inherited citations have re-verification deadline 2026-05-26 or 2026-05-27.

### 2b. Foundational — re-verified directly 2026-05-13

These were re-fetched in this session and supersede stale numbers in the stub:

- **Next.js 16.2.4** (LTS to Oct 2027; Turbopack default; Node 20.9+; TS 5.1+) — https://nextjs.org/docs/app/guides/upgrading/version-16 — retrieved 2026-05-13. (Stub said 16.2.6; that version not yet released.)
- **NestJS 11.1.19** (Apr 13 2026) — https://github.com/nestjs/nest/releases/tag/v11.1.19 — retrieved 2026-05-13.
- **nestjs-zod 5.3.0** (Apr 5 2026) — https://www.npmjs.com/package/nestjs-zod — retrieved 2026-05-13.
- **Kubb 3.8.1** with Zod v4 support — https://kubb.dev/plugins/plugin-zod — retrieved 2026-05-13.
- **Mongoose 9.6.1** with transaction sequential-ops constraint — https://mongoosejs.com/docs/transactions.html — retrieved 2026-05-13.
- **Mongoose parallel-in-transaction issue #14603** (Atlas serverless "Cannot pin multiple connections") — https://github.com/Automattic/mongoose/issues/14603 — retrieved 2026-05-13.
- **Better Auth 1.5.0** (Mar 2026; org plugin matured + Infrastructure offering) — https://github.com/better-auth/better-auth/releases/tag/v1.5.0 — retrieved 2026-05-13.
- **Better Auth Organization plugin** — https://www.better-auth.com/docs/plugins/organization — retrieved 2026-05-13.
- **Better Auth Passkey plugin** — https://www.mintlify.com/better-auth/better-auth/authentication/passkey — retrieved 2026-05-13.
- **Expo SDK 54** (Sept 10 2025; RN 0.81; React 19.1; last to support Old Architecture; precompiled iOS XCFrameworks) — https://expo.dev/changelog/sdk-54 — retrieved 2026-05-13.
- **MongoDB Atlas M0 free tier limits** (512 MB; 3 search indexes; 50-stage agg cap; 1 cluster/project) — https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/ — retrieved 2026-05-13.
- **Atlas Search on M0 compatibility** (3 indexes incl. vector; 3KB index def; 10k synonyms doc cap) — https://www.mongodb.com/docs/atlas/atlas-search/about/feature-compatibility/ — retrieved 2026-05-13.

### 2c. Appointment-domain — researched 2026-05-13

- **Schedule-X React** (modern calendar; `useNextCalendarApp` SSR hook; MIT) — https://schedule-x.dev/docs/calendar/react — retrieved 2026-05-13.
- **Schedule-X GitHub** (2,246 stars; active 2026) — https://github.com/schedule-x/schedule-x/ — retrieved 2026-05-13.
- **ical-generator** (RFC 5545 RRULE; Day.js/Luxon/moment/Temporal-aware; v10.1.0 24 days ago) — https://www.npmjs.com/package/ical-generator — retrieved 2026-05-13.
- **WhatsApp Cloud API pricing 2026** (Marketing ₹0.8631 +10%; Utility ₹0.115; Service free in 24h; per-message billing) — https://developers.facebook.com/docs/whatsapp/pricing/ — retrieved 2026-05-13.
- **WhatsApp India BSP rates 2026** — https://wavixo.io/pricing-update-effective-from-january-1 — retrieved 2026-05-13.
- **MSG91 SMS India pricing** (₹0.13-0.25/msg) — https://msg91.com/in/pricing/sms — retrieved 2026-05-13.
- **MSG91 WhatsApp 2026 pricing** (no markup on Meta rates) — https://msg91.com/guide/whatsapp-pricing-update-2026-and-save-with-msg91 — retrieved 2026-05-13.
- **MSG91 DLT registration** (₹1,500 premium + ₹5,000 operator; 3-7 day approval) — https://help.msg91.com/article/348-dlt-registration — retrieved 2026-05-13.
- **Razorpay Subscriptions APIs** (Plans + Subscriptions; trial + upfront amount) — https://razorpay.com/docs/payments/subscriptions/apis/ — retrieved 2026-05-13.
- **Razorpay UPI Autopay deprecation** (UPI Collect deprecated 2026-02-28; UPI Intent/QR going forward) — https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction/ — retrieved 2026-05-13.
- **Razorpay Recurring Payments** — https://razorpay.com/docs/payments/recurring-payments — retrieved 2026-05-13.
- **Google Calendar `events.watch`** (webhook channels; renew before 7 days) — https://developers.google.com/workspace/calendar/api/v3/reference/events/watch — retrieved 2026-05-13.
- **Google Calendar `nextSyncToken` incremental sync** — https://developers.google.com/workspace/calendar/api/guides/sync — retrieved 2026-05-13.
- **Microsoft Graph event delta query** — https://learn.microsoft.com/en-us/graph/api/event-delta?view=graph-rest-1.0 — retrieved 2026-05-13.
- **Microsoft Graph change-notification webhooks** (≤3s response; 1k subs/mailbox) — https://learn.microsoft.com/en-us/graph/change-notifications-delivery-webhooks?tabs=http — retrieved 2026-05-13.
- **Slot algorithm reference (Slotflow docs)** (TZ-aware grid alignment) — https://docs.slotflow.dev/concepts/slot-computation — retrieved 2026-05-13.
- **Slot algorithm reference (OnSched docs)** (operating hours intersect unavailabilities) — https://docs.onsched.com/v3.0/docs/calculating-availability — retrieved 2026-05-13.
- **Mongo concurrent booking patterns** (atomic findOneAndUpdate w/ status guard) — https://oneuptime.com/blog/post/2026-03-31-mongodb-appointment-scheduling-system/view — retrieved 2026-05-13.
- **Upstash Workflow + QStash schedule docs** (cron + delayed jobs; 500/day free) — https://upstash.com/docs/workflow/howto/schedule — retrieved 2026-05-13.
- **Upstash QStash WhatsApp reminder example** — https://upstash.com/blog/qstash-reminder — retrieved 2026-05-13.
- **Expo Push Notifications** (free; 600/s/project rate limit) — https://docs.expo.dev/push-notifications/sending-notifications — retrieved 2026-05-13.
- **Expo Push FAQ** (no Expo Go on Android SDK 53+; need dev build) — https://docs.expo.dev/push-notifications/faq — retrieved 2026-05-13.
- **TanStack Query v5 SSR + hydration patterns** (Next.js App Router; HydrationBoundary + dehydrate) — https://tanstack.com/query/v5/docs/framework/react/guides/advanced-ssr — retrieved 2026-05-13.
- **Temporal proposal docs** (ES2026 Stage 3; ZonedDateTime IANA TZ) — https://tc39.es/proposal-temporal/docs/zoneddatetime.html — retrieved 2026-05-13.
- **Temporal browser support analysis** (Chrome/Edge/Firefox supported; Safari NOT YET) — https://blog.openreplay.com/replace-date-temporal/ — retrieved 2026-05-13.
- **MDN Temporal page** — https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal — retrieved 2026-05-13.
- **RFC 9457 Problem Details for HTTP APIs** — https://www.rfc-editor.org/rfc/rfc9457 — retrieved 2026-05-13.
- **@camcima/nestjs-rfc9457** (NestJS RFC 9457 filter with kebab-case slugs) — https://github.com/camcima/nestjs-rfc9457 — retrieved 2026-05-13.
- **India DPDP Act 2023 compliance overview** (consent + retention + ₹250 cr penalty) — https://www.unifiedchambers.com/dpdp-compliance-india — retrieved 2026-05-13.
- **DPDP for appointment-booking workflows** (consent at point of collection; data minimization) — https://www.caller.digital/blog/dpdp-act-compliance-checklist-voice-ai-india — retrieved 2026-05-13.
- **DPDP for customer-data e-commerce** — https://www.dpdpa.com/blogs/dpdpa_ecommerce_compliance_customer_data.html — retrieved 2026-05-13.
- **Cal.com / cal.diy 2026 architecture context** (multi-tenant removed from OSS April 2026; confirms our differentiation) — https://cal.com/blog/cal-diy-open-source-to-closed-source — retrieved 2026-05-13.
- **Atlas concurrent booking pattern** — https://edocbits.com/handling-concurrent-bookings-in-a-mern-stack-application-best-practices/ — retrieved 2026-05-13.

## 3. Decisions log (D17+ project-specific; D1-D16 inherited)

- **D17**: Adopt full v1 launch across all 5 verticals with Google + Outlook 2-way calendar sync in MVP (user choice 2026-05-13).
- **D18**: Schedule-X free + custom resource grid for calendar UI (ADR-007).
- **D19**: MSG91 BSP for WhatsApp + SMS in v1; Meta direct in v1.1 via `MessagingProviderPort` (ADR-008).
- **D20**: On-the-fly slot computation + Redis 60s cache + invalidation on outbox events (ADR-009).
- **D21**: `date-fns-tz` + `@js-temporal/polyfill`; native Temporal deferred to v1.2 (ADR-010).
- **D22**: Recurring packages = upfront booking with per-session reschedule (ADR-011).
- **D23**: Per-business configurable deposit policy with platform defaults (ADR-012).
- **D24**: Better Auth Organization plugin: business = org; customers unaffiliated (ADR-013).
- **D25**: UPI Intent / UPI QR / Cards only; UPI Collect Autopay deprecated 2026-02-28 (ADR-014).
- **D26**: DPDP Act 2023 consent module folds into auth-service in Phase 5 (not separate phase); codified by `dpdp-consent-discipline.mdc`.
- **D27**: Mongoose 9 sequential-ops-in-transactions constraint codified as `mongoose-transaction-discipline.mdc` + ESLint rule.
- **D28**: WhatsApp template category discipline: reminders are Utility only; Marketing reserved for promos behind feature flag.
- **D29**: 3 Atlas Search index slots allocated: `appointment.appointments`, `catalog.services`, `staff.profiles`. Customers + reviews use indexed find.
- **D30**: Google `watch` channels renewed via 7-day QStash cron; Outlook subscriptions renewed every 3 days.
- **D31**: New rule files added: `appointment-domain.mdc`, `mongoose-transaction-discipline.mdc`, `dpdp-consent-discipline.mdc` (drafts in [docs/architecture/rule-drafts.md](../architecture/rule-drafts.md) pending PR-2 agent-mode session).

## 4. Open questions (deferred to per-phase deep research)

These will be closed in subsequent phase research notes:

- **Phase 5**: OTP rate-limit final values — defaulted to 3/phone/hr · 5/IP/min · 10/device/day; validate against MSG91 + Better Auth defaults.
- **Phase 8**: Vertical seed template content — engage 1 domain expert per vertical or use defaults derived from competitor research.
- **Phase 11**: Outlook OAuth app — platform-owned multi-tenant Azure AD app vs per-business — default platform-owned.
- **Phase 12**: Razorpay account ownership — Razorpay Route (platform is merchant of record, takes commission) vs per-business Razorpay accounts — default Razorpay Route.
- **Phase 14**: WhatsApp template approval workflow — platform-fixed Utility templates v1; business-editable Marketing templates behind feature flag v1.1.
- **Phase 14**: Reminder send-out for staff — opt-in default at staff invite? Or auto-on per business policy?
- **Phase 16-19**: Subdomain strategy — `book.example.com/{business-slug}` v1; per-business custom subdomain v1.1.
- **Phase 20**: Embeddable widget design + auth model — defer to v1.1.
- **Phase 22**: PostHog Cloud region — EU vs upcoming India region (if available) — confirm DPDP cross-border transfer rules at launch.

## 5. Implementation checklist

- [x] Research note (this file) — full citation pass complete.
- [x] All 11 baseline `.cursor/rules/*.mdc` rules copied from restaurant-ordering template.
- [x] `AGENTS.md` + `CLAUDE.md` + `README.md` + `.gitignore` + `.github/copilot-instructions.md`.
- [x] 3 subagents in `.cursor/agents/` (code-reviewer, research-note-validator, phase-acceptance-validator).
- [x] Parent plan (detailed) — [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md).
- [x] ADR template + ADR-001..ADR-014 skeletons in `docs/architecture/decisions/`.
- [x] Rule drafts for `appointment-domain.mdc` + `mongoose-transaction-discipline.mdc` + `dpdp-consent-discipline.mdc` stashed in `docs/architecture/rule-drafts.md`.
- [ ] PR-1 scaffold via `pnpm dlx create-turbo@latest --example with-nestjs` + Next.js + Expo + 13 Nest libraries — DEFERRED to agent-mode session.
- [ ] PR-2 `.cursor/rules/appointment-domain.mdc` + `mongoose-transaction-discipline.mdc` + `dpdp-consent-discipline.mdc` written from stash + `.github/instructions/` mirrors — DEFERRED to agent-mode session.
- [ ] PR-3 docs(architecture): README rewrite + `docs/architecture/dep-graph.svg` + ADR finalization — DEFERRED.
- [ ] PR-4 CI workflows (10 yml files) + 23 milestones + Workstream labels — DEFERRED.
- [ ] PR-5 docker-compose dev stack — DEFERRED.
- [ ] PR-6 design system (DESIGN.md + design-tokens + ui + ui-native + axe-core) — DEFERRED.
- [ ] PR-7 Oracle deploy runbook + infra — DEFERRED.
- [ ] PR-8 Future-docs runbooks — DEFERRED.
- [ ] First green CI run — DEFERRED to PR-4 completion.

## 6. Versions

DEFERRED to PR-1 scaffold time. CLI installs will produce concrete `pnpm ls --depth=0` output committed to this section. Until then, treat the published latest as authoritative per `always-latest-docs.mdc`.

Expected after PR-1 (per 2026-05-13 verification):

- `next` ^16.2.4
- `@nestjs/core` ^11.1.19
- `nestjs-zod` ^5.3.0
- `zod` ^4.x
- `mongoose` ^9.6.1
- `better-auth` ^1.5.0
- `@thallesp/nestjs-better-auth` ^2.6.x
- `@kubb/plugin-zod` ^3.8.x
- `@schedule-x/react` latest at install
- `@schedule-x/theme-default` latest at install
- `ical-generator` ^10.1.x
- `date-fns-tz` ^3.x
- `@js-temporal/polyfill` ^0.5.x
- `@camcima/nestjs-rfc9457` latest at install
- `expo` ^54.x

## 7. Status

Full research note authored 2026-05-13 alongside detailed parent plan. Citations all retrieval-dated within 14-day freshness window; next re-verification deadline **2026-05-27**.

Next agent-mode session should execute, in order:

1. PR-1 scaffold (Turborepo + apps + services + packages via CLI).
2. PR-2 apply 3 stashed rule drafts → `.cursor/rules/` + `.github/instructions/` mirrors; delete `docs/architecture/rule-drafts.md`.
3. PR-3 README rewrite + dep-graph.svg + final ADR review.
4. Proceed through PR-4 .. PR-8 per parent plan §8.
