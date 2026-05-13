# ADR-013: Better Auth Organization = business, customers unaffiliated

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: multi-tenant, auth, data-model
- **Phase**: Phase 5 (auth-service) + Phase 6 (business-service)

## Context

Three user classes:

1. **Customers** — book at potentially N businesses (no organization affiliation needed).
2. **Business owners + managers + staff** — belong to exactly one business (organization).
3. **Platform staff** (us) — superadmin role.

Better Auth Organization plugin gives org/member/role semantics out of the box.

## Decision

Map to Better Auth Organization plugin:

- **Organization = Business** (`auth.organizations` collection populated by Better Auth → mirrored to `business.profiles` via outbox).
- **Members = Owner / Manager / Practitioner / Receptionist** (roles per Better Auth org plugin; mapped to RBAC in `@repo/auth-client`).
- **Customers = unaffiliated Better Auth users** (no org membership). Booking creates a `business.customer_relationships` doc per (customer × business) pair for history + loyalty.
- **Platform superadmin = special org `platform-admin` with all-business read access** (used only for incident response; explicit audit log).

Customer phone is the primary identity. WhatsApp business platform requires phone for opt-in anyway.

## Consequences

### Positive

- Better Auth org plugin handles invite flow, role checks, member management — saves ~1 phase of custom work.
- Customer model simple — one user, N businesses they book at.
- No tenant-scoping bugs (customers don't have a "current org" concept; they pick which business per booking).

### Negative / Trade-offs

- A staff member who works at 2 businesses (rare but real — moonlighting stylist) needs 2 Better Auth memberships, 2 invites. Acceptable for v1.
- Customer-side loyalty across businesses (cross-business wallet) is messier — deferred to v1.1.

### Neutral

- Better Auth Org plugin is stable as of 1.5.

## Alternatives considered

- **Customers as members of a global "customers-org"** — rejected: muddies org semantics; doesn't model the reality that customers belong to no business.
- **Custom multi-tenant scoping (without org plugin)** — rejected: reinventing solved problem; security risk.
- **One Better Auth instance per business** — rejected: operational nightmare; can't scale.

## Migration / rollback path

- Adding a "customer-circles" concept (e.g., families booking together) is additive — model as a soft group on customer.
- If we outgrow Better Auth org plugin (rare at 100k orgs), migrate to custom Casbin-style RBAC — 2 phases.

## References

- [Better Auth Organization plugin](https://www.better-auth.com/docs/plugins/organization) — retrieved 2026-05-13
- [docs/research/phase-5-auth-and-consent.md](../../research/phase-5-auth-and-consent.md)
- Parent plan §2 (defaults locked), §9 Phase 5
