# ADR-006: Free-tier-first hosting + 70% burn alerting

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: hosting, cost, free-tier, observability
- **Phase**: Phase 0 (PR-4 burn cron) — Phase 22 launch

## Context

Pre-revenue solo project. Cost must be ~₹0/month for the first ~50 active businesses (~5k monthly bookings). Every dependency choice cites a free-tier line item with retrieval-dated docs. Codified in [`free-tier-budget.mdc`](../../../.cursor/rules/free-tier-budget.mdc).

## Decision

Use only free-tier services with 70% burn-rate alerts:

- **Compute** — Oracle Always Free A1.Flex (Mumbai, 4 OCPU + 24 GB RAM ARM) for api-gateway; Vercel Hobby for web apps; Expo EAS free tier for mobile builds.
- **Data** — MongoDB Atlas M0 Mumbai (1 cluster, 512 MB, 3 search indexes); Upstash Redis Free (256 MB, 500K cmds/mo); Cloudflare R2 (10 GB-mo, free egress).
- **External** — Razorpay (no monthly fee, per-tx commission); MSG91 (pay-as-you-go SMS/WhatsApp, no platform fee for low volume); Resend (3K emails/mo free); Expo Push (free); Sentry (Developer plan free); Grafana Cloud (free tier); PostHog Cloud EU (1M events/mo free); Upstash QStash (500 messages/day free).

Allocate the **3 Atlas Search index slots** explicitly in research notes:

- 1: `appointment.appointments` (admin date-range + business + staff queries)
- 2: `catalog.services` (customer-facing fuzzy search)
- 3: `staff.profiles` (admin staff lookup)

Weekly burn cron (`scripts/free-tier-quota-burn.ts`) opens upgrade-path research note when any quota hits 70%.

## Consequences

### Positive

- ₹0/month operating cost until ~50 active businesses.
- Forces discipline on data model + caching (a tax that catches scaling issues early).

### Negative / Trade-offs

- Atlas M0 512 MB caps active business count (~50); archival cron needed at 60%.
- Vercel Hobby blocks team/org features (acceptable for single-IC project).
- QStash 500/day = ~125 bookings/day with 4 reminders each — at the wall; upgrade path documented.
- Atlas Search 3-index hard cap means we forgo full-text on customers/reviews collections in v1 (use indexed find instead).

### Neutral

- Free-tier limits are well-documented and burnable; upgrade pricing is reasonable.

## Alternatives considered

- **AWS Free Tier** — rejected: 12-month limit on most useful services; expires forcing migration.
- **Heroku/Render free** — rejected: cold-start latency hurts slot availability UX; also heavily restricted.
- **Self-hosted everything on Oracle** — rejected: MongoDB self-host on 24 GB RAM is doable but operations burden + DR pain.

## Migration / rollback path

- 70% burn alert → research-note issue → upgrade path documented per service. See `scaling-up.md`.
- Estimated upgrade cost at ~500 active businesses: Atlas M2 ($9/mo) + Upstash Pay-as-you-go (~$5/mo) + QStash Standard ($10/mo) ≈ $25/mo.

## References

- [`free-tier-budget.mdc`](../../../.cursor/rules/free-tier-budget.mdc)
- [docs/runbooks/scaling-up.md](../../runbooks/scaling-up.md) (to be written at PR-8)
- [Atlas M0 limits](https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/) — retrieved 2026-05-13
- [Vercel Hobby tier](https://vercel.com/docs/limits) — retrieved 2026-05-13
- Parent plan §6, §9 Phase 22
