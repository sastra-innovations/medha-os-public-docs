# Tenant Isolation

MedhaOS is designed to support tenant, workspace and operating-domain boundaries for governed AI workflows. This page describes the concept without making absolute isolation guarantees.

## Boundary Types

Tenant boundaries may represent separate organizations, business units, teams, projects, workspaces, regions or other operating domains. In governed AI systems, those boundaries can affect:

- Data access.
- Retrieved context.
- Persistent memory, local intelligence candidates/adapters, retrieval
  representations, workflow state and their associated custody keys.
- Model-path permissions.
- Approval routing.
- Audit and observability views.

## Tenant Context With Every Request

Governed requests should carry tenant or workspace context. Without that context, an AI workflow may not know which knowledge base, policy, memory state or approval path applies.

## Data, Memory And Workflow State

Tenant isolation is not only about source data. It also applies to derived
context, previous interactions, workflow state, cache boundaries, approved
scope-local learning material, private adapters, evaluation artefacts,
approval records and operational evidence. The same Medha architecture never
authorises the sharing of those artefacts across people, organisations,
Spaces, cells or deployment profiles.

## Cross-Tenant Risks

Cross-tenant access risks can arise when context, memory, cached results or workflow state are reused outside their intended boundary. MedhaOS governance patterns are designed to reduce those risks through scoped context, permission evaluation and deployment-specific controls.

## Deployment Dependencies

The strength of tenant isolation depends on product controls, integration boundaries, enterprise configuration, operational procedures and deployment architecture. Public documentation should therefore use conservative language: MedhaOS is designed to support tenant isolation, and enterprise production validation is still required.

## Related Documentation

- [Privacy and data boundaries](privacy-and-data-boundaries.md)
- [Auditability and evidence](auditability-and-evidence.md)
- [Tenant-isolated AI workflow](../reference-patterns/tenant-isolated-ai-workflow.md)
