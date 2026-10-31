# MedhaOS Overview

MedhaOS is Sastra Innovations' enterprise AI governance and control layer. It is designed to connect AI reasoning with enterprise identity, permissions, policies, approvals and accountability.

## Why Operational Governance Matters

Enterprise AI workflows often involve sensitive data, delegated authority, regulated processes, shared knowledge bases and business systems that carry operational risk. Model access alone does not answer questions such as:

- Who is making the request?
- Which tenant, workspace or operating domain applies?
- What data and context are permitted?
- Which model paths are approved for the request?
- Does the next step require human approval?
- What evidence should be retained for review?

MedhaOS addresses these governance questions at the workflow boundary.

## Identity, Authority, Context And Accountability

Governed AI workflows need identity and authority before execution. The requester's role, tenant, policy scope and intended action determine what context can be retrieved, which model paths are permitted and whether a human approval step is required.

MedhaOS is designed to make the AI control envelope explicit. It consumes the
current decisions of the canonical Foundation authorities—Identity, Action
Access, Tenancy, Policy, Privacy, Licensed Entitlements and Audit—rather than
recreating their records or authority. It does not replace business ownership;
it helps route AI-assisted work through identity-aware, policy-controlled and
observable boundaries.

## Position In The Sastra Stack

MedhaOS sits between AI reasoning and enterprise execution:

- [Medha](https://github.com/sastra-innovations/medha-public-docs) provides reasoning, retrieval, context assembly, task-aware model routing and recommendations.
- MedhaOS governs the AI permit, budget, model-path, approval, promotion,
  rollback and evidence-envelope decisions that consume current Foundation
  authority. Audit independently preserves immutable attributable receipts;
  operational telemetry remains separate from audit evidence.
- [SastraPDF](https://sastra.io/products/sastrapdf) provides document intelligence and document workflow actions.
- Connected enterprise systems remain systems of record and execution surfaces.

This separation helps teams evaluate reasoning, governance and execution independently while still understanding how the products can work together.

## Intended Audiences

This repository is intended for:

- Enterprise technology and security leaders.
- AI governance and risk teams.
- Solution architects and technical evaluators.
- Product and innovation teams defining governed workflows.
- Prospective design partners evaluating pre-commercial technology.
- Developers researching enterprise AI governance patterns.

## Governance Designed Into Workflow

AI governance is most useful when it is part of the workflow rather than a review step added after execution. MedhaOS is documented here as a conceptual control layer for permission-aware AI access, scoped context, policy-controlled actions, human approval and evidence-driven review.

## Related Documentation

- [Product boundaries](product-boundaries.md)
- [Governance capabilities](governance-capabilities.md)
- [Conceptual architecture](conceptual-architecture.md)
- [Integration with Medha and SastraPDF](integration-with-medha-and-sastrapdf.md)
