# Governed Model Routing

This conceptual reference pattern distinguishes Medha's task-aware model selection from MedhaOS model-route governance.

## Conceptual Flow

1. Medha identifies task requirements.
2. MedhaOS evaluates the approved model catalog or model paths.
3. MedhaOS applies data classification and policy constraints.
4. A permitted route is selected.
5. Medha performs reasoning through the permitted route.
6. MedhaOS evaluates output policy.
7. Traceability records the model-path decision.

```mermaid
flowchart TD
  Task["Task requirements from Medha"] --> Policy["MedhaOS model-path policy"]
  Policy --> DataClass["Data classification and boundary checks"]
  DataClass --> Route{"Route permitted?"}
  Route -->|Yes| Reason["Medha reasoning through permitted path"]
  Route -->|No| Deny["Deny, fallback or escalate"]
  Reason --> Output["Output policy evaluation"]
  Output --> Trace["Traceability evidence"]
  Deny --> Trace
```

## Governance Considerations

- Medha evaluates task suitability.
- MedhaOS governs permitted model paths, providers, deployment boundaries and data-handling rules.
- Medha selects within boundaries permitted by MedhaOS.
- Fallback behavior should respect the same policy constraints.
- This pattern does not claim automated evaluation guarantees or production routing performance.

## Related Documentation

- [Model and prompt governance](../docs/model-and-prompt-governance.md)
- [Privacy and data boundaries](../docs/privacy-and-data-boundaries.md)
- [Product boundaries](../docs/product-boundaries.md)
