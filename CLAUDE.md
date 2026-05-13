# CLAUDE.md €” Appointment Booking Platform

Entry point for Claude Code (and other Anthropic-based coding agents) working on this repo. Mirrors [`AGENTS.md`](AGENTS.md) per the [agentsmd.net](https://agentsmd.net) nearest-wins lookup.

## Read in order

1. **Project overview + commands** -> [`.github/copilot-instructions.md`](.github/copilot-instructions.md)
2. **Path-specific rules** -> [`.cursor/rules/`](.cursor/rules/) (+ 3 pending rule drafts in [`docs/architecture/rule-drafts.md`](docs/architecture/rule-drafts.md) for PR-2 application)
3. **Parent plan (live)** -> [`.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md`](.cursor/plans/appointment-booking-detailed_cf21c2a8.plan.md)
4. **ADRs (14)** -> [`docs/architecture/decisions/`](docs/architecture/decisions/)
5. **Research notes** -> [`docs/research/`](docs/research/) (Phase 0 full + Phase 5-15 stubs)

For the full rule index + subagent list, see [`AGENTS.md`](AGENTS.md). The two files are intentionally synchronized - single content, two filenames.

## Hard preferences

- **Never** spawn subagents with `model: "composer-2-fast"` - see [`.cursor/rules/no-composer-2.mdc`](.cursor/rules/no-composer-2.mdc).
- **Never** import another `services/*` module directly - use outbox events or the gateway client.
- **Never** commit a `.env*` file.
- **Always** open a research note before code in a new package.
- **Always** verify dependency docs via WebFetch with retrieval date <=14 days.

If you can read this file, you have everything you need to work productively on this repo.