# MedhaOS Public Documentation

**MedhaOS is Sastra Innovations' enterprise AI governance and control layer for identity-aware, policy-controlled and accountable AI workflows.**

This repository contains public documentation and conceptual reference patterns for MedhaOS. It is written for enterprise decision-makers, architects, security leaders, governance teams, technical evaluators and prospective design partners evaluating governed AI-native systems.

## What MedhaOS Addresses

Enterprise AI needs more than model access. Teams need identity-aware permissions, tenant boundaries, policy enforcement, human approvals, auditability, observability and controlled execution around AI-assisted workflows.

MedhaOS provides the governance and operational control layer in the Sastra product stack. It connects AI reasoning to enterprise identity, permissions, policies, approvals and accountability without becoming the reasoning engine or the system that performs every business operation.

## Role In The Sastra Product Stack

| Product or system | Primary role |
| --- | --- |
| [MedhaOS](https://sastra.io/products/medhaos) | The AI governance and control plane: it consumes current Foundation identity, access, tenancy, policy, privacy, entitlement and Audit authorities to govern AI permits, budgets, model-path constraints, approvals, revocation, promotion, rollback and controlled execution boundaries. It does not replace those authorities. |
| [Medha](https://sastra.io/products/medha) | Multi-model reasoning, retrieval, persistent context, semantic caching, task-aware model routing, context assembly, workflow intelligence, recommendations and proposed actions. |
| [SastraPDF](https://sastra.io/products/sastrapdf) | Document ingestion, extraction, document understanding, review, transformation, document operations and governed document workflow actions. |
| Connected enterprise systems | Systems of record, business applications, workflow destinations and execution surfaces. |

Medha may recommend or propose an action. Foundation authorities establish
current identity, access, tenant placement, policy and privacy constraints;
MedhaOS evaluates and enforces the resulting AI execution envelope. An
accountable person may approve, edit or reject sensitive actions. The connected
enterprise application or SastraPDF performs the actual operation, while Audit
independently preserves attributable receipts and MedhaOS preserves its own
governance history.

## Governance Capability and Design Areas

- Identity-aware AI access
- Role-based access control (RBAC)
- Tenant and workspace isolation
- Policy evaluation and enforcement boundaries
- Approval-controlled workflows
- Privacy and sensitive-data controls
- Auditability and decision evidence
- Observability
- Prompt and model governance
- Approved model-path controls
- Controlled tool and action execution boundaries
- Human accountability
- Private and hybrid deployment governance
- Bounded, policy-driven autonomy

## Documentation

| Area | Start here |
| --- | --- |
| Product overview | [Overview](docs/overview.md) |
| Product boundaries | [Product boundaries](docs/product-boundaries.md) |
| Governance capabilities | [Governance capabilities](docs/governance-capabilities.md) |
| Conceptual architecture | [Conceptual architecture](docs/conceptual-architecture.md) |
| Identity and access | [Identity and access](docs/identity-and-access.md) |
| Tenant isolation | [Tenant isolation](docs/tenant-isolation.md) |
| Policy and approvals | [Policy and approvals](docs/policy-and-approvals.md) |
| Privacy and data boundaries | [Privacy and data boundaries](docs/privacy-and-data-boundaries.md) |
| Auditability and evidence | [Auditability and evidence](docs/auditability-and-evidence.md) |
| Observability | [Observability](docs/observability.md) |
| Model and prompt governance | [Model and prompt governance](docs/model-and-prompt-governance.md) |
| Controlled execution | [Controlled execution](docs/controlled-execution.md) |
| Human accountability and autonomy | [Human accountability and autonomy](docs/human-accountability-and-autonomy.md) |
| Private and hybrid governance | [Private and hybrid governance](docs/private-hybrid-governance.md) |
| Integration with Medha and SastraPDF | [Integration with Medha and SastraPDF](docs/integration-with-medha-and-sastrapdf.md) |
| Use cases | [Use cases](docs/use-cases.md) |
| Product status | [Product status](docs/product-status.md) |
| FAQ | [FAQ](docs/faq.md) |
| Glossary | [Glossary](docs/glossary.md) |

## Reference Patterns

| Pattern | Focus |
| --- | --- |
| [Reference patterns index](reference-patterns/README.md) | Purpose, limitations and navigation. |
| [Permission-aware knowledge access](reference-patterns/permission-aware-knowledge-access.md) | Permission-scoped knowledge retrieval and traceable responses. |
| [Approval-controlled workflow action](reference-patterns/approval-controlled-workflow-action.md) | Proposed actions, approval decisions and connected-system execution. |
| [Tenant-isolated AI workflow](reference-patterns/tenant-isolated-ai-workflow.md) | Tenant-scoped context, policy evaluation and validation considerations. |
| [Governed model routing](reference-patterns/governed-model-routing.md) | Medha task-aware selection inside MedhaOS-approved model paths. |
| [Private and hybrid AI governance](reference-patterns/private-hybrid-ai-governance.md) | Governance across enterprise-controlled and approved external boundaries. |

## Current Product Status

MedhaOS has completed internal private-alpha testing. Current work focuses on technical hardening, documentation, beta restart preparation, defined-workflow validation and preparation for design-partner evaluation. MedhaOS remains pre-commercial and has not yet completed enterprise production validation.

## Official Links

- [Sastra Innovations](https://sastra.io)
- [MedhaOS](https://sastra.io/products/medhaos)
- [Medha](https://sastra.io/products/medha)
- [SastraPDF](https://sastra.io/products/sastrapdf)
- [Platform architecture](https://sastra.io/platform/architecture)
- [Enterprise AI governance](https://sastra.io/solutions/enterprise-ai-governance)
- [Private and hybrid AI deployment](https://sastra.io/solutions/private-hybrid-ai-deployment)
- [Policy-aware automation](https://sastra.io/solutions/policy-aware-automation)
- [Umbrella documentation](https://github.com/sastra-innovations/sastra-public-docs)
- [Medha public documentation](https://github.com/sastra-innovations/medha-public-docs)

## Repository Disclosure Boundary

This repository documents a proprietary product. It does not include product source code, internal service names, infrastructure topology, credentials, private endpoints, storage schemas, security-sensitive configuration, unresolved security findings or an open-source software license.

## Identity Clarification

Sastra Innovations (OPC) Private Limited is an independent software and enterprise AI company based in Hyderabad, India. It is not affiliated with SASTRA Deemed University or Sastra Robotics.

© 2026 Sastra Innovations (OPC) Private Limited. All rights reserved.
