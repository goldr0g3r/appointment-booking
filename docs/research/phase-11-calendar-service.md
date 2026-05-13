# Phase-11 Research Note — calendar-service

**Phase:** 11
**Topic:** Google Calendar + Microsoft Graph (Outlook) 2-way sync; webhook channel renewal; sync-token persistence; conflict resolution; loop prevention.
**Owner:** @goldr0g3r
**Status:** STUB.
**Parent plan:** [.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md](../../.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md) §9 Phase 11

## 1. Goal

Ship `services/calendar-service` providing:

- OAuth connect flows for Google + Outlook (PKCE; encrypted refresh tokens at rest)
- Outbound sync: platform appointment.created → external calendar event create (within 30s)
- Inbound sync: external event change → platform sees + flags conflict on dashboard
- Webhook receivers: Google `events.watch` + Microsoft Graph subscription
- Sync-token persistence per (staff × calendar source)
- Conflict resolution: external event in same window as platform booking → flag on dashboard, DO NOT auto-cancel
- Sync-loop prevention: tag platform-created events with `x-source: appointment-booking` extended property; ignore on inbound webhook
- Channel renewal: Google 7-day TTL → renew at 5d via QStash cron; Outlook 3-day TTL → renew at 2d

Tier-2 coverage (≥70%) with E2E happy-path required.

## 2. Citations

Carries Phase 0 #11-#13 (Google watch, Google nextSyncToken, MS Graph delta, MS Graph webhooks). Additional at kickoff:

- Google Calendar API v3 latest SDK version
- @microsoft/microsoft-graph-client SDK version
- OAuth scope minimization audit (Google calendar.events vs calendar.events.owned)
- Multi-tenant Azure AD app registration steps
- Webhook signature verification patterns

## 3. Decisions to lock

- D-P11-1: Sync-token + refresh-token encrypted at rest with KMS-style key (use Mongo encrypted-fields or envelope encryption via `@repo/utils`).
- D-P11-2: Webhook endpoint responds 200 immediately, offloads processing to outbox (per MS Graph <3s rule).
- D-P11-3: Conflict resolution = DASHBOARD ALERT only (never auto-cancel customer booking).
- D-P11-4: Sync-loop prevention via `x-source` extended property tag (Google) + categories field (Outlook).
- D-P11-5: Nightly reconciliation cron compares external `events.list` against platform appointments; Sentry alert on drift.

## 4. Open questions

- Outlook Azure AD app: platform-owned multi-tenant (one app, businesses authorize) vs per-business app — confirm at kickoff. Default platform-owned (less ops burden).
- Apple Calendar (CalDAV) support — defer to v1.1; not natively webhook-driven.
- Calendar selection: sync to "primary" calendar by default, or let staff pick a specific calendar?
- Time-zone mismatch handling: external event in staff's TZ vs business TZ → store as UTC, render in business TZ on dashboard.

## 5. Implementation checklist

- [ ] Research note expanded.
- [ ] `services/calendar-service/` scaffolded.
- [ ] OAuth connect endpoints (Google + Outlook) with PKCE.
- [ ] Encrypted refresh-token storage helper in `@repo/utils`.
- [ ] Outbound sync subscriber on `appointment.created.v1` etc.
- [ ] Inbound webhook receivers with signature verification.
- [ ] Sync-token persistence + incremental delta processing.
- [ ] Loop prevention via extended property / categories.
- [ ] QStash cron: Google 5d renewal + Outlook 2d renewal + nightly reconciliation.
- [ ] Tier-2 tests + E2E happy-path (platform booking appears in linked Google Calendar <30s; external event flags on dashboard <30s).
- [ ] Phase-acceptance PR.

## 6. Versions

DEFERRED.

## 7. Status

Stub.
