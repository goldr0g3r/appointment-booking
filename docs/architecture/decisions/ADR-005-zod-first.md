# ADR-005: Zod-first APIs with RFC 9457 error envelope (no class-validator)

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: api, validation, error-handling, codegen
- **Phase**: Phases 2 + 4 (`@repo/validators` + api-gateway exception filter)

## Context

NestJS canonically uses `class-validator` + `class-transformer` decorators for DTO validation. But:

1. **Single source of truth** is impossible with class-validator — we'd need separate Zod schemas for client-side validation (booking forms), then duplicate as class-validator DTOs on server.
2. **Kubb 3** generates TanStack Query hooks from OpenAPI; Zod-first → OpenAPI → Kubb gives us end-to-end type safety with one schema definition.
3. **RFC 9457 (Problem Details for HTTP APIs)** is the modern error envelope standard; class-validator's default error shape is incompatible.

## Decision

Adopt **`nestjs-zod` 5.3+** with `createZodDto()` for every request/response DTO. Define schemas in `@repo/validators/src/<service>/<entity>.ts`; consume from controllers + frontend.

Use **`@camcima/nestjs-rfc9457`** as the global exception filter to emit RFC 9457-compliant `application/problem+json` responses. Map Zod validation errors to `{ type, title, status: 400, detail, instance, errors: [...] }`.

Generate OpenAPI 3.1 spec from Zod via `nestjs-zod` + serve to **Kubb 3.8+** (which supports Zod v4) to generate TanStack Query v5 hooks consumed by web + mobile apps.

Codified in [`api-type-safety.mdc`](../../../.cursor/rules/api-type-safety.mdc).

## Consequences

### Positive

- One schema file = client validation + server validation + OpenAPI doc + TS types + TanStack Query hook.
- RFC 9457 errors are introspectable + machine-actionable by frontends.
- No drift between client and server validators.

### Negative / Trade-offs

- `class-validator` decorator ergonomics (`@IsEmail()`) replaced by Zod schemas (`z.string().email()`) — minor relearn.
- RFC 9457 wire format slightly more verbose than ad-hoc `{ message: string }` — irrelevant at scale.

### Neutral

- nestjs-zod 5.x has stable API; Zod v4 supported through Kubb 3.8.

## Alternatives considered

- **class-validator + manual frontend Zod schemas** — rejected: drift inevitable.
- **TypeBox** — rejected: smaller ecosystem; nestjs-typebox less mature.
- **tRPC** — rejected: would require frontend coupling to tRPC client; we have mobile (Expo) where REST + Kubb hooks are cleaner.

## Migration / rollback path

- Migrating away from Zod would invalidate the entire `@repo/validators` package. Mitigation: keep API contracts in `@repo/openapi-spec` (which is generated FROM Zod schemas at build time) as the wire-level source of truth.

## References

- [nestjs-zod 5.3 on npm](https://www.npmjs.com/package/nestjs-zod) — retrieved 2026-05-13
- [Kubb plugin-zod docs](https://kubb.dev/plugins/plugin-zod) — retrieved 2026-05-13
- [@camcima/nestjs-rfc9457](https://github.com/camcima/nestjs-rfc9457) — retrieved 2026-05-13
- [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) — retrieved 2026-05-13
- [`api-type-safety.mdc`](../../../.cursor/rules/api-type-safety.mdc)
- Parent plan §3, §9 Phase 2, Phase 4
