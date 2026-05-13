# ADR-012: Per-business configurable deposit + refund window

- **Status**: Accepted
- **Date**: 2026-05-13
- **Deciders**: @goldr0g3r
- **Tags**: deposit, refund, business-config
- **Phase**: Phase 13 (deposit-service)

## Context

No-show rate varies enormously by vertical:

- Dental: 15-25% (high)
- Salon: 8-12% (medium)
- Tutoring: 5-8% (low; subscription model)
- Physio: 10-15% (medium)
- Consultants: 20-30% (high; pricing power)

A platform-fixed deposit policy (e.g., always 20%) would over-tax low-no-show salons and under-protect dental clinics.

## Decision

**Per-business configurable** deposit policy with sensible defaults:

```text
business.depositPolicy:
  enabled: boolean (default false)
  kind: 'percent' | 'flat' (default 'percent')
  value: number (default 10 if percent; 500 if flat INR)
  refundWindowHours: number (default 24; range 0-72)
  forfeitOnNoShow: boolean (default true)
```

Per-service override allowed (`service.depositPolicy`) for one-off services (e.g., bridal salon package with 50% deposit).

Codified in `appointment-domain.mdc`.

## Consequences

### Positive

- Each business optimizes for its no-show pattern.
- Marketing message: "you control your no-show policy" beats "platform mandates 20%".

### Negative / Trade-offs

- Business owner UX must explain trade-offs (UI tooltip + dental-clinic preset).
- Per-service overrides add UI surface (deferred to v1.1).

### Neutral

- Razorpay handles both percent + flat deposit flows.

## Alternatives considered

- **Platform-fixed 20%** — rejected: misaligned with low-no-show salons.
- **Platform-fixed 0% (no deposits)** — rejected: defeats the killer feature for dental.
- **Per-customer trust score** — rejected: complex; cold-start problem; deferred to v2 ML feature.

## Migration / rollback path

- Schema is forward-compatible. Adding new `kind` values (e.g., `'tiered'`) is additive.

## References

- [docs/research/phase-13-deposit-service.md](../../research/phase-13-deposit-service.md)
- [`appointment-domain.mdc`](../../../.cursor/rules/appointment-domain.mdc) (PR-2)
- Parent plan §2 (defaults locked), §9 Phase 13
