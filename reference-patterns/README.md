# MedhaOS Reference Patterns

These reference patterns describe conceptual MedhaOS governance architectures. They are not production blueprints, completed deployments or implementation guides.

## Purpose

The patterns help enterprise evaluators reason about identity-aware access, tenant boundaries, policy decisions, approvals, model-path governance, private or hybrid deployment and evidence boundaries.

## Audience

They are written for architects, security leaders, governance teams, technical evaluators, product teams and prospective design partners.

## Limitations

The patterns intentionally avoid internal infrastructure topology, service names, credentials, private endpoints, ports, schemas, proprietary algorithms and security-sensitive configuration. Actual deployment design requires organization-specific validation.

## Pattern Index

| Pattern | Focus |
| --- | --- |
| [Permission-aware knowledge access](permission-aware-knowledge-access.md) | Authenticated request, permission-scoped knowledge, Medha reasoning and traceable response. |
| [Approval-controlled workflow action](approval-controlled-workflow-action.md) | Medha proposal, MedhaOS approval boundary and connected-system execution. |
| [Tenant-isolated AI workflow](tenant-isolated-ai-workflow.md) | Tenant-scoped data, memory, policy, reasoning and observability. |
| [Governed model routing](governed-model-routing.md) | Medha task-aware selection within MedhaOS-approved model paths. |
| [Private and hybrid AI governance](private-hybrid-ai-governance.md) | Governance across enterprise-controlled and approved external boundaries. |

## Relationship To Medha And SastraPDF

Medha provides reasoning, retrieval, context and recommendations. MedhaOS provides governance and control. SastraPDF provides document intelligence and document actions when the workflow is document-heavy.

## Related Documentation

- [Conceptual architecture](../docs/conceptual-architecture.md)
- [Product boundaries](../docs/product-boundaries.md)
- [Use cases](../docs/use-cases.md)
