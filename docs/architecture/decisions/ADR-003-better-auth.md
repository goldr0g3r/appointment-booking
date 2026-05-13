# ADR-003: Better Auth over NextAuth (phone OTP + passkey + organization plugin)

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: auth, multi-tenant, india, security
- **Phase**: Phase 5 (auth-service)

## Context

The platform has three user classes with different auth needs:

1. **Customers** (booking appointments) — phone OTP is the only frictionless auth in India.
2. **Business owners / managers** — passkey/WebAuthn (high-trust, daily admin use).
3. **Staff** (practitioners, receptionists) — invite-based, passkey enrollment via WhatsApp link.

Multi-tenant model: each business is an Organization with staff as members; customers are unaffiliated users with per-booking relationships.

NextAuth (Auth.js) is Next.js-centric; we need first-class NestJS support since the gateway is Nest. Better Auth 1.5 (March 2026) has matured organization, phone-OTP, and passkey plugins, plus an official NestJS adapter (`@thallesp/nestjs-better-auth` 2.6).

## Decision

Adopt **Better Auth 1.5+** with the following plugins:

- `@better-auth/phone-otp` — customers
- `@better-auth/passkey` (SimpleWebAuthn) — owners/managers/staff
- `@better-auth/organization` — business = org, staff = members, customers = unaffiliated
- `@thallesp/nestjs-better-auth` — NestJS guard + decorator integration

OTP rate-limits (closes stub Q P5): 3/phone/hr · 5/IP/min · 10/device/day. Enforced via Upstash rate-limit.

## Consequences

### Positive

- First-class NestJS integration (no shimming Next.js patterns into Nest).
- Organization plugin gives us multi-tenant member roles for free.
- Passkey support is critical for India where SMS OTP costs ~₹0.115 each + adds 5-10s friction.
- Self-host friendly (no per-MAU fees).

### Negative / Trade-offs

- Better Auth is newer (1.x) — less battle-tested than NextAuth (5+ years).
- Phone OTP delivery still requires SMS provider (MSG91 — see ADR-008).
- Passkey adoption among non-tech-savvy salon owners may be slow → fallback to phone OTP for owners too.

### Neutral

- Better Auth's new "Infrastructure" hosted offering (March 2026) is available if we want managed; we'll stay self-hosted on the gateway for v1.

## Alternatives considered

- **Auth.js (NextAuth)** — rejected: Next.js-centric; awkward in Nest gateway.
- **Clerk** — rejected: per-MAU pricing breaks free-tier model; vendor lock-in.
- **Custom auth on Mongo** — rejected: passkey + multi-org are complex to build correctly; security risk.
- **Better Auth without org plugin (use custom multi-tenant)** — rejected: org plugin is mature in 1.5 and saves ~1 phase of work.

## Migration / rollback path

- All plugins are official; swap to NextAuth or Clerk would require a full auth re-write (~2 phases). Mitigation: keep the `AuthPort` interface in `packages/utils` so callers don't import Better Auth directly.

## References

- [Better Auth 1.5 release notes](https://github.com/better-auth/better-auth/releases/tag/v1.5.0) — retrieved 2026-05-13
- [Organization plugin docs](https://www.better-auth.com/docs/plugins/organization) — retrieved 2026-05-13
- [Passkey plugin docs](https://www.mintlify.com/better-auth/better-auth/authentication/passkey) — retrieved 2026-05-13
- [@thallesp/nestjs-better-auth on npm](https://www.npmjs.com/package/@thallesp/nestjs-better-auth) — retrieved 2026-05-13
- [docs/research/phase-5-auth-and-consent.md](../../research/phase-5-auth-and-consent.md)
- Parent plan §9 Phase 5
