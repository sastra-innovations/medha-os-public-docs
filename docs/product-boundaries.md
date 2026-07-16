# Product Boundaries

MedhaOS works inside the broader Sastra product stack, but it has a distinct responsibility: governance and operational control. This page separates reasoning, authorization, document processing and business execution.

## Responsibility Comparison

| Product or system | Owns | Does not own |
| --- | --- | --- |
| Medha | Reasoning, retrieval, persistent context, semantic caching, task-aware model routing, context assembly, workflow intelligence, recommendations and proposed actions. | Identity enforcement, RBAC, tenant isolation, policy approval, audit authority, privacy-control boundaries, final business execution or document operation execution. |
| MedhaOS | Identity and authorization boundaries, RBAC, tenant isolation, policy evaluation, approval controls, privacy and sensitive-data boundaries, prompt and model governance, allowed model-path constraints, auditability, observability, controlled execution boundaries and human-accountability controls. | Core reasoning, semantic retrieval, document extraction, document transformation or direct ownership of every business operation. |
| SastraPDF | Document ingestion, extraction and document understanding, review and transformation, more than 70 document operations, document workflow actions and governed document execution. | General AI governance, identity policy ownership, broad model-path governance or Medha's reasoning responsibilities. |
| Connected enterprise systems | Systems of record, business state, enterprise data, workflow destinations and actual business operations. | AI reasoning, Sastra product governance logic or document intelligence capabilities unless separately integrated. |

## Reasoning Versus Authorization

Medha evaluates task suitability, assembles context and performs reasoning-oriented model selection or routing. MedhaOS governs which model paths, providers, deployment boundaries and data-handling rules are permitted. Medha selects within the boundaries permitted by MedhaOS.

## Recommendations Versus Approvals

Medha may propose a response, recommendation or next step. MedhaOS evaluates whether the proposed step is allowed, denied, escalated or routed for human approval. An accountable person may approve, edit or reject sensitive actions before the connected system or SastraPDF performs the operation.

## Governance Versus Business Execution

MedhaOS provides control and evidence boundaries around an operation. It should not be described as the component that directly performs every business operation. The connected business system remains responsible for its own transaction, record or workflow action.

## Document Processing Versus AI Governance

SastraPDF owns document intelligence and document actions. MedhaOS can govern who may initiate, approve or observe those actions, but it is not the document-processing engine.

## Related Documentation

- [Overview](overview.md)
- [Controlled execution](controlled-execution.md)
- [Model and prompt governance](model-and-prompt-governance.md)
- [Integration with Medha and SastraPDF](integration-with-medha-and-sastrapdf.md)
