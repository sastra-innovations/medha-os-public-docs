# Product Boundaries

MedhaOS works inside the broader Sastra product stack, but it has a distinct responsibility: governance and operational control. This page separates reasoning, authorization, document processing and business execution.

## Responsibility Comparison

| Product or system | Owns | Does not own |
| --- | --- | --- |
| Medha | Reasoning, retrieval, persistent context, semantic caching, task-aware model routing, context assembly, workflow intelligence, recommendations and proposed actions. | Canonical identity/access/tenancy/policy/privacy/entitlement records, Audit history, final business execution or document operation execution. |
| MedhaOS | AI permits, budgets, model-path constraints, governed execution fencing, approval routing, promotion/limitation/rollback and its append-only governance history. It consumes current Foundation authority and emits attributable governance receipts. | The canonical owner of identity, RBAC, access, tenancy, policy, privacy, entitlement, Audit history, core reasoning, document extraction, document transformation, or every business operation. |
| SastraPDF | Document ingestion, extraction and document understanding, review and transformation, more than 70 document operations, document workflow actions and governed document execution. | General AI governance, identity policy ownership, broad model-path governance or Medha's reasoning responsibilities. |
| Connected enterprise systems | Systems of record, business state, enterprise data, workflow destinations and actual business operations. | AI reasoning, Sastra product governance logic or document intelligence capabilities unless separately integrated. |

## Reasoning Versus Authorization

Medha evaluates task suitability, assembles context and performs reasoning-oriented model selection or routing. Foundation authorities determine current access, placement, purpose and policy facts. MedhaOS governs which model paths, providers, deployment boundaries and AI execution routes are permitted from those facts. Medha selects only within that envelope.

## Recommendations Versus Approvals

Medha may propose a response, recommendation or next step and retain a
decision-debt candidate. MedhaOS evaluates whether the AI-assisted step is
allowed, denied, fenced or routed. A candidate’s resolver, due/review posture
or material consequence does not itself create a Decision case: a current
Policy rule may require a routing request, and Decision independently admits
the accountable case. An accountable person may then approve, edit or reject
that admitted case before the connected system or SastraPDF independently
performs its operation.

## Governance Versus Business Execution

MedhaOS provides control and evidence boundaries around an operation. It should not be described as the component that directly performs every business operation. The connected business system remains responsible for its own transaction, record or workflow action.

## Document Processing Versus AI Governance

SastraPDF owns document intelligence and document actions. MedhaOS can govern who may initiate, approve or observe those actions, but it is not the document-processing engine.

## Related Documentation

- [Overview](overview.md)
- [Controlled execution](controlled-execution.md)
- [Model and prompt governance](model-and-prompt-governance.md)
- [Integration with Medha and SastraPDF](integration-with-medha-and-sastrapdf.md)
