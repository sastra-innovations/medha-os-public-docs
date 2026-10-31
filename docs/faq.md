# MedhaOS FAQ

This FAQ answers practical questions about MedhaOS with conservative public wording. It is intended for enterprise evaluators, architects, governance teams and prospective design partners.

## What Is MedhaOS?

MedhaOS is Sastra Innovations' enterprise AI governance and control layer for identity-aware, policy-controlled and accountable AI workflows.

## Is MedhaOS The Same As Medha?

No. Medha provides reasoning, retrieval, persistent context, semantic caching,
task-aware model routing and workflow intelligence. Foundation services retain
identity, RBAC/access, tenancy, policy, privacy and Audit authority. MedhaOS
provides the AI governance and control envelope—permits, budgets, approved
routes, approval routing, fencing, promotion and rollback—using those current
authorities.

## Is MedhaOS A Chatbot?

No. MedhaOS is not positioned as a conversational assistant. It is a governance and control layer for enterprise AI workflows.

## Does MedhaOS Perform AI Reasoning?

MedhaOS is not the reasoning engine. Medha performs reasoning-oriented tasks,
while canonical Foundation services retain identity, access, tenancy, policy,
privacy and Audit authority. MedhaOS governs the AI permit, model-path,
approval and evidence envelope from those current authorities.

## What Does Identity-Aware AI Mean?

Identity-aware AI means the workflow considers who or what is making a request before exposing context, model paths, tools or actions. Identity can influence permission checks, tenant scope, approval routing and evidence requirements.

## What Is RBAC In An AI Workflow?

RBAC maps roles to permitted resources and actions. In an AI workflow, RBAC can influence which knowledge sources are available, which proposed actions are allowed and which steps require review.

## How Does MedhaOS Support Tenant Isolation?

Tenancy remains the canonical authority for placement and isolation. MedhaOS is
designed to fence the resulting AI route so data, context, memory, scope-local
intelligence candidates and governance history remain bound to the applicable
tenant or workspace. The strength of isolation depends on product controls,
integration design, deployment architecture and validation.

## Does MedhaOS Make An Organization Compliant?

No. MedhaOS architecture and controls can support an organization's compliance programme, but MedhaOS does not automatically make an organization compliant. Legal, regulatory and operational obligations depend on the organization's processes, deployment design and independent validation.

## Does MedhaOS Hold HIPAA, GDPR, SOC 2 Or ISO Certifications?

This repository does not claim any HIPAA, GDPR, SOC 2 or ISO certification for MedhaOS.

## How Are Approvals Handled?

Conceptually, MedhaOS can route sensitive proposed actions for human approval. A reviewer should receive request context, policy result, proposed action details and evidence needed to approve, edit, reject or escalate.

## Does MedhaOS Allow Autonomous Execution?

MedhaOS is documented around bounded, policy-driven autonomy rather than unrestricted autonomous agents. Sensitive actions should remain subject to identity, policy, approval, revocation and evidence boundaries.

## How Does MedhaOS Govern Model Routing?

Medha evaluates task suitability and performs reasoning-oriented model selection or routing. MedhaOS governs which model paths, providers, deployment boundaries and data-handling rules are permitted. Medha selects within the boundaries permitted by MedhaOS.

## How Does MedhaOS Work With SastraPDF?

SastraPDF provides document intelligence and document workflow actions. MedhaOS can govern who may initiate, approve or observe those actions and what evidence should be preserved around them.

## Can MedhaOS Support Private Or Hybrid Deployment?

MedhaOS is designed for private and hybrid governance patterns where organizations need enterprise-controlled boundaries, approved model paths and data-handling constraints. Actual deployment design and validation depend on organizational requirements.

## Is MedhaOS Ready For Production Use?

MedhaOS has completed internal private-alpha testing. Current work focuses on technical hardening, documentation, beta restart preparation, defined-workflow validation and preparation for design-partner evaluation. MedhaOS remains pre-commercial and has not yet completed enterprise production validation.

## How Can An Organization Discuss A Design-Partner Evaluation?

Organizations can start with the [MedhaOS product page](https://sastra.io/products/medhaos), [enterprise AI governance page](https://sastra.io/solutions/enterprise-ai-governance) or [Sastra Innovations website](https://sastra.io). Evaluation discussions should be scoped around a defined workflow, data boundaries, governance requirements and validation criteria.

## Related Documentation

- [Product status](product-status.md)
- [Product boundaries](product-boundaries.md)
- [Governance capabilities](governance-capabilities.md)
