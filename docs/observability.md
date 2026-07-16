# Observability

MedhaOS observability concepts focus on operational visibility into governed AI workflows. This page avoids monitoring topology, vendor products, dashboards, internal metrics and alert thresholds.

## What Governance Teams Need To See

Governed AI systems need visibility into:

- AI requests.
- Identity and tenant context.
- Policy decisions.
- Approval events.
- Model-path decisions.
- Workflow actions.
- Errors and exceptions.
- Escalation paths.
- Operational trends that may require hardening.

## Operational Investigation

Observability helps teams investigate why a workflow behaved in a particular way. For example, reviewers may need to know whether a response was blocked by policy, routed to a different model path, held for approval or denied because of tenant scope.

## Governance Review

Governance review may look for patterns such as repeated approval overrides, denied actions, unusual model-path constraints or workflows that require additional policy design. Public documentation describes these patterns conceptually and does not publish internal metrics.

## Relationship To Auditability

Auditability preserves decision evidence. Observability helps operators understand behavior over time. Both are useful for hardening governed AI workflows, but neither should be described as a certification by itself.

## Related Documentation

- [Auditability and evidence](auditability-and-evidence.md)
- [Conceptual architecture](conceptual-architecture.md)
- [Governed model routing](../reference-patterns/governed-model-routing.md)
