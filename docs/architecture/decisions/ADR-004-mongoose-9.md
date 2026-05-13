# ADR-004: Mongoose 9 over Prisma (flexible nested docs + template inheritance)

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: data, database, orm
- **Phase**: Phase 3 (`@repo/database` package)

## Context

We need an ODM/ORM for MongoDB Atlas (single cluster, free tier). Two viable options: Mongoose 9 (mature MongoDB ODM, schema-flexible) vs Prisma (great DX but its MongoDB connector is less mature; relational-leaning conventions feel awkward on document data).

Inherited template (LotusGift v2 + restaurant-ordering) uses Mongoose; switching costs a redesign of every service's data layer.

Domain has many nested + polymorphic shapes: appointment.recurringPackages with RRULE strings, business.workingHours per weekday (array of weekday → ranges), intake.responses with vertical-specific JSON schemas — these are awkward in Prisma's relational mental model.

## Decision

Adopt **Mongoose 9.6+** via `@repo/database` with a `forFeature(namespace)` helper enforcing `<service>.<entity>` collection names (per `deployment-mode.mdc`).

Codify the Mongoose 9 sequential-ops-in-transactions constraint (see ADR-009 cross-ref) via `mongoose-transaction-discipline.mdc` rule + ESLint rule.

## Consequences

### Positive

- Battle-tested in MongoDB ecosystem; deep aggregation pipeline support for insights-service.
- Schema flexibility for polymorphic intake-form responses + RRULE-based appointments.
- Template inheritance — zero retraining for contributors familiar with LotusGift v2.
- Atlas Search index DSL is first-class.

### Negative / Trade-offs

- **Sequential ops in transactions** (Mongoose 9 constraint) — Promise.all forbidden; ESLint rule mandatory.
- No compile-time SQL-like query checking (mitigated by Zod schemas at write/read boundaries).
- Schema migrations are bespoke (use `migrate-mongo` per Phase 3 research note).

### Neutral

- Atlas M0 has 50-stage aggregation cap — fine for our queries.

## Alternatives considered

- **Prisma with MongoDB connector** — rejected: less mature; relational mental model fights nested-doc domain.
- **TypeORM** — rejected: MongoDB support is afterthought; community fragmented.
- **Native MongoDB driver** — rejected: too much boilerplate; we want some abstraction.

## Migration / rollback path

- If Mongo proves wrong (e.g., need ACID joins across collections at scale), switch to Postgres + Prisma is a 4+ phase rewrite. Mitigation: keep all DB access behind repository interfaces in each service; never leak Mongoose document types into business logic.

## References

- [Mongoose 9.6 release](https://github.com/Automattic/mongoose/releases) — retrieved 2026-05-13
- [Mongoose Transactions docs](https://mongoosejs.com/docs/transactions.html) — retrieved 2026-05-13
- [docs/research/phase-3-database.md](../../research/phase-3-database.md)
- Parent plan §3, §7
