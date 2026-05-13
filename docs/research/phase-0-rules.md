# Phase-0 Research Note - Rules, Skills, Subagents, Foundational Stack (STUB)

**Phase:** 0 (foundation)
**Topic:** Cursor rules, Copilot instructions, agent skills, subagents, and verified-current foundational dependencies for Appointment Booking Platform.
**Owner:** @goldr0g3r
**Status:** STUB - inherits foundational citations from [restaurant-ordering's phase-0-rules.md](https://github.com/goldr0g3r/restaurant-ordering/blob/main/docs/research/phase-0-rules.md). Project-specific dependency citations and decisions DEFERRED to the next deep-research session.
**Parent plan:** [.cursor/plans/appointment_booking_architecture_a7e8b3c5.plan.md](../../.cursor/plans/appointment_booking_architecture_a7e8b3c5.plan.md)

## 1. Goal

Ship the persistent guidance layer for the Appointment Booking Platform monorepo before any product code lands. Until the project-specific deep-research session runs, this note INHERITS the foundational citations + decisions from [restaurant-ordering](https://github.com/goldr0g3r/restaurant-ordering)'s `docs/research/phase-0-rules.md` (verified 2026-05-13, within the 14-day freshness window).

## 2. Inherited citations

See [restaurant-ordering/docs/research/phase-0-rules.md §2a](https://github.com/goldr0g3r/restaurant-ordering/blob/main/docs/research/phase-0-rules.md#2a-foundational-verified-2026-05-13-directly-or-2026-05-12-in-the-lotusgift-parent-project-within-the-14-day-freshness-window) for 18 retrieval-dated foundational citations covering: Next.js 16.2.6, Expo SDK (latest via `create-expo-app@latest`), Mongoose 9.6.1, Razorpay Payments Suite, WhatsApp Cloud API, Vercel Hobby tier, Cloudflare R2 free tier, Upstash Redis free tier, Copilot custom instructions, nestjs-zod 5.3, Kubb v3, @thallesp/nestjs-better-auth 2.6, Better-Auth Organization plugin, PostHog Node SDK, Oracle Always Free, MongoDB Atlas M0, Atlas Search on M0, Cursor rule/agent/skill formats.

All inherited citations have re-verification deadline 2026-05-26 or 2026-05-27.

## 3. Project-specific citations DEFERRED

The next deep-research session for this project must `WebFetch` and add retrieval-dated citations for the following domain-specific dependencies:

- Calendly API competitor research (if any).
- Razorpay Subscriptions API (recurring deposits / membership plans).
- MSG91 SMS + WhatsApp BSP API.
- `react-big-calendar` or `fullcalendar` (web calendar UX).
- iCal / .ics generation library (calendar export).
- Google Calendar / Outlook 2-way sync APIs.

## 4. Inherited decisions log

See [restaurant-ordering's phase-0-rules.md §3](https://github.com/goldr0g3r/restaurant-ordering/blob/main/docs/research/phase-0-rules.md#3-decisions-log) for D1-D16 covering: rule format, rule size cap, `excludeAgent` policy, `AGENTS.md` + `CLAUDE.md` co-location, skill + subagent locations, `no-composer-2` naming, Mongoose 9 over Mongoose 8, Next.js 16, Expo managed workflow, TanStack Query v5, image storage on Cloudflare R2, cache on Upstash Redis Free, KOT print library shortlist.

## 5. Project-specific open questions

See parent plan's "Open questions" section. Deep research will close these in subsequent sessions.

## 6. Implementation checklist

- [x] Research note stub committed (this file)
- [x] All 14 `.cursor/rules/*.mdc` rules (copied from restaurant-ordering template)
- [x] `AGENTS.md` + `CLAUDE.md` + `README.md` + `.gitignore` + `.github/copilot-instructions.md`
- [x] 3 subagents in `.cursor/agents/`
- [x] Parent plan stub committed
- [ ] `restaurant-domain.mdc`-equivalent rule for this project's domain - DEFERRED to deep-research session
- [ ] All 14 `.github/instructions/*.instructions.md` Copilot mirrors - DEFERRED
- [ ] `pnpm install` + scaffolding via `pnpm dlx create-turbo@latest` + Next.js + Expo - DEFERRED to PR-1
- [ ] First green CI run - DEFERRED to PR-4

## 7. Versions

DEFERRED - locked at PR-1 scaffold time. Until then, treat the published latest as authoritative.

## 8. Status

Stub authored 2026-05-13 alongside parent plan stub during the pilot-first scaffolding session. Deep research + project-specific citation pass scheduled for a future session.