# GitHub Copilot Instructions €” Appointment Booking Platform

Loaded automatically by GitHub Copilot. Mirrors [`../AGENTS.md`](../AGENTS.md) + [`../CLAUDE.md`](../CLAUDE.md) so all AI coding agents (Copilot, Cursor, Claude Code, Codex, etc.) work from the same source of truth.

## Project

Multi-staff and multi-resource appointment booking with deposit collection, automated WhatsApp/SMS reminders, and customer self-rebooking links. India-first, free-tier-first, mobile-and-web.

## Architecture

Modular monolith: a single `apps/api-gateway` Node process hosts every business module as a Nest library under `services/*`. Single MongoDB Atlas cluster with collection-namespacing per service. Outbox is transport-agnostic via the `OutboxPort` interface - in-process `EventEmitter` for MVP, swap to Upstash Workflow + QStash post-revenue.

## Build / validation commands (after Phase 0 scaffolding lands)

```bash
pnpm install
pnpm dev                                    # all apps via Turborepo
pnpm build
pnpm test                                   # Jest + Vitest + RN-testing-library
pnpm e2e                                    # Playwright + axe-core (web); Detox/Maestro (mobile)
pnpm lint
pnpm openapi:generate && pnpm api:generate  # Zod -> OpenAPI -> Kubb hooks
```

## Read for full context

- [`../AGENTS.md`](../AGENTS.md) - rule index, subagent list, hard preferences.
- [`../.cursor/rules/`](../.cursor/rules/) - 14 always-applied + path-scoped rules.
- [`../.cursor/plans/`](../.cursor/plans/) - parent plan + sub-plans.
- [`../docs/research/`](../docs/research/) - retrieval-dated dependency citations.

## Hard preferences

- **Never** commit a `.env*` file.
- **Always** validate API request/response with Zod (`createZodDto`) - no `class-validator`.
- **Always** publish events via `OutboxPort.publish(event, { session })` inside the same Mongo transaction.
- **Always** open a research note before writing code in a new package.
- **Always** verify dependency docs via WebFetch with retrieval date <=14 days.