# ADR-002: Modular monolith over microservices

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: architecture, deployment, free-tier
- **Phase**: Phase 0 — Phase 4 (`apps/api-gateway` shell binds the decision)

## Context

We have 13 business services to ship and a free-tier hosting budget (Oracle Always Free A1.Flex = single VM; Atlas M0 = 1 cluster). Microservices-per-service would require multiple VMs (busts free tier), multiple databases (Atlas only allows 1 free cluster), and inter-service network hops that hurt p95 latency.

Architectural template inherited from LotusGift v2 + restaurant-ordering proven this pattern at 13+ services with no operational regression.

## Decision

Ship every business service as a NestJS library (`nest g library <name>`) under `services/*`, mounted into one `apps/api-gateway` Nest application running as a single Node process on Oracle A1.Flex. Single MongoDB Atlas M0 cluster with collection-namespacing per service (`<service>.<entity>` — e.g. `appointment.appointments`).

Inter-service communication via in-process `OutboxPort` (EventEmitter for MVP, Upstash Workflow + QStash post-revenue per `scaling-up.md`). Codified in [`deployment-mode.mdc`](../../../.cursor/rules/deployment-mode.mdc).

## Consequences

### Positive

- Fits within Oracle Always Free + Atlas M0 free tier.
- Sub-millisecond inter-service "RPC" via in-process function call.
- Single deployment unit = simple CI/CD + rollback.
- Per-service Nest module + collection namespace preserves logical isolation; splitting later is mechanical.

### Negative / Trade-offs

- All services share Node event loop — one blocking service degrades all (mitigated by tracing alerts on p95 per route).
- Cannot scale individual services independently — must scale whole gateway.
- Risk of accidental cross-service imports (mitigated by `architecture-layers.mdc` enforced via dep-cruiser).

### Neutral

- Code organization mirrors microservices semantics; future split path is preserved.

## Alternatives considered

- **Microservices on K8s** — rejected: free-tier infeasible; operational complexity overshoots a 1-IC team.
- **Serverless (Vercel functions + Mongo)** — rejected: cold starts hurt slot-availability latency; persistent WebSocket / SSE for live calendar updates is awkward.
- **Modular monolith on Vercel** — rejected: Vercel Hobby compute limits + serverless cold starts; Oracle gives a persistent process with predictable latency.

## Migration / rollback path

- See [docs/runbooks/scaling-up.md](../../runbooks/scaling-up.md) for the GMV-triggered split criteria (~5K daily bookings = split appointment-service first).

## References

- [docs/research/phase-0-rules.md](../../research/phase-0-rules.md) — Oracle + Atlas M0 citations
- [`deployment-mode.mdc`](../../../.cursor/rules/deployment-mode.mdc)
- [`architecture-layers.mdc`](../../../.cursor/rules/architecture-layers.mdc)
- Parent plan §1, §3
