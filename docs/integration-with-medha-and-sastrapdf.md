# Integration With Medha And SastraPDF

MedhaOS can work with Medha, SastraPDF and connected enterprise applications to support governed, document-heavy and workflow-aware enterprise AI patterns.

## Product Responsibilities

```mermaid
flowchart LR
  Medha["Medha: reasoning, retrieval and recommendations"]
  MedhaOS["Foundation authority references + MedhaOS AI envelope"]
  SastraPDF["SastraPDF: document intelligence and document actions"]
  Systems["Enterprise systems: records and operations"]

  Medha --> MedhaOS
  SastraPDF --> MedhaOS
  MedhaOS --> Systems
  MedhaOS --> SastraPDF
  Systems --> MedhaOS
```

The diagram is conceptual. It shows responsibility boundaries, not internal topology.

## Governed Document-Heavy Workflows

A document-heavy workflow may involve SastraPDF extracting and processing
document context, Medha reasoning over permitted knowledge, canonical
Foundation services determining current identity/access/tenancy/policy/privacy,
and MedhaOS governing the resulting AI model-path, permit, approval and
governance-evidence envelope.

For example:

1. A user requests a document review workflow.
2. Foundation authorities establish current identity, access, tenant placement,
   policy and privacy boundaries; MedhaOS consumes them for the AI envelope.
3. SastraPDF extracts document content and prepares document actions.
4. Medha reasons over approved document and enterprise context.
5. MedhaOS evaluates whether the proposed output or action requires approval.
6. SastraPDF or a connected enterprise application performs the approved operation.
7. MedhaOS records governance evidence around the workflow.

## Independent And Combined Evaluation

Each product can be evaluated independently:

- Medha for reasoning, retrieval, context and AI orchestration.
- MedhaOS for AI permits, budgets, model paths, approval routing, governance
  history and controlled execution fencing; Audit independently owns immutable
  attributable receipts.
- SastraPDF for document intelligence and document workflow operations.

They can also be evaluated together for workflows that require reasoning, governance and document execution in one integrated pattern.

## Related Documentation

- [Product boundaries](product-boundaries.md)
- [Controlled execution](controlled-execution.md)
- [Umbrella documentation](https://github.com/sastra-innovations/sastra-public-docs)
- [Medha public documentation](https://github.com/sastra-innovations/medha-public-docs)
