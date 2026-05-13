# AGENTS.md €” Appointment Booking Platform

Entry point for non-Copilot AI coding agents (Cursor agents, Claude Code, OpenAI Codex, Aider, Cline, Continue, etc.). Follows the [agentsmd.net](https://agentsmd.net) nearest-wins lookup convention.

## Project

Multi-staff and multi-resource appointment booking with deposit collection, automated WhatsApp/SMS reminders, and customer self-rebooking links. India-first, free-tier-first, mobile-and-web.

Domain: service businesses (salons, dental clinics, physiotherapy clinics, tutoring academies, consultants).

Architecture: modular monolith of Nest libraries mounted by a single `apps/api-gateway` process. Same template as [LotusGift v2](https://github.com/goldr0g3r/lotusgift) (corporate gifting reference build) and [restaurant-ordering](https://github.com/goldr0g3r/restaurant-ordering) (greenfield reference build). Per-project deltas (services list, app stack overrides, performance profile) live in the parent plan.

## Read in order

1. **Project overview + commands** -> [`.github/copilot-instructions.md`](.github/copilot-instructions.md)
2. **Path-specific rules** -> [`.cursor/rules/`](.cursor/rules/) (14 baseline rules + 3 pending rule drafts in [`docs/architecture/rule-drafts.md`](docs/architecture/rule-drafts.md) for PR-2 application)
3. **Parent plan (live)** -> [`.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md`](.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md)
4. **ADRs (14)** -> [`docs/architecture/decisions/`](docs/architecture/decisions/) (each architectural decision recorded with context, alternatives, migration path)
5. **Research notes** -> [`docs/research/`](docs/research/) — Phase 0 (full) + Phase 5-15 stubs. Every dependency choice has a retrieval-dated citation per [`always-latest-docs.mdc`](.cursor/rules/always-latest-docs.mdc).

## Rule index

| Rule | Scope | Always-apply? |
|------|-------|---------------|
| [always-latest-docs](.cursor/rules/always-latest-docs.mdc) | repo-wide | yes |
| [analytics-instrumentation](.cursor/rules/analytics-instrumentation.mdc) | apps + services | path-scoped |
| [api-type-safety](.cursor/rules/api-type-safety.mdc) | API layer | path-scoped |
| [architecture-layers](.cursor/rules/architecture-layers.mdc) | repo-wide | yes |
| [commit-conventions](.cursor/rules/commit-conventions.mdc) | repo-wide | yes |
| [deployment-mode](.cursor/rules/deployment-mode.mdc) | repo-wide | yes |
| [design-discovery](.cursor/rules/design-discovery.mdc) | frontend + UI | path-scoped |
| [event-driven-discipline](.cursor/rules/event-driven-discipline.mdc) | services + events | path-scoped |
| [free-tier-budget](.cursor/rules/free-tier-budget.mdc) | repo-wide | yes |
| [microservice-boundaries](.cursor/rules/microservice-boundaries.mdc) | services | path-scoped |
| [no-composer-2](.cursor/rules/no-composer-2.mdc) | subagent spawning | yes |
| [research-note-per-module](.cursor/rules/research-note-per-module.mdc) | repo-wide | yes |
| [secrets-and-secrets-handling](.cursor/rules/secrets-and-secrets-handling.mdc) | repo-wide | yes |
| [test-coverage](.cursor/rules/test-coverage.mdc) | repo-wide | yes |

## Subagents available (Cursor)

- [`code-reviewer`](.cursor/agents/code-reviewer.md) - proactive code review after edits.
- [`research-note-validator`](.cursor/agents/research-note-validator.md) - validates research notes against `always-latest-docs` + `research-note-per-module`.
- [`phase-acceptance-validator`](.cursor/agents/phase-acceptance-validator.md) - closes-out a phase via the phase-acceptance issue checklist.

## Hard preferences

- **Never** spawn `Task` subagents with `model: "composer-2-fast"` - see [`no-composer-2`](.cursor/rules/no-composer-2.mdc).
- **Never** import another `services/*` module directly - use outbox events or the gateway client.
- **Never** commit a `.env*` file - see [`secrets-and-secrets-handling`](.cursor/rules/secrets-and-secrets-handling.mdc).
- **Always** open a research note before code in a new package - see [`research-note-per-module`](.cursor/rules/research-note-per-module.mdc).
- **Always** verify dependency docs via WebFetch with retrieval date <=14 days - see [`always-latest-docs`](.cursor/rules/always-latest-docs.mdc).

If you can read this file, you have everything you need to work productively on this repo.