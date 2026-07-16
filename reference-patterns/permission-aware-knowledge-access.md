# Permission-Aware Knowledge Access

This conceptual reference pattern shows how MedhaOS can govern enterprise knowledge access before and after Medha reasons over permitted context.

## Conceptual Flow

1. Authenticate the requester.
2. Establish tenant and role.
3. Evaluate access policy.
4. Scope permitted knowledge.
5. Medha retrieves and reasons over approved context.
6. MedhaOS evaluates output policy.
7. Route to human review where required.
8. Return a traceable response.

```mermaid
flowchart TD
  Request["Authenticated enterprise request"] --> Scope["Tenant and role scope"]
  Scope --> Access["Access policy evaluation"]
  Access --> Knowledge["Permission-scoped knowledge"]
  Knowledge --> Medha["Medha retrieval and reasoning"]
  Medha --> Output["Proposed answer"]
  Output --> Policy["Output policy evaluation"]
  Policy --> Review{"Human review required?"}
  Review -->|Yes| Human["Reviewer approves, edits or rejects"]
  Review -->|No| Response["Traceable response"]
  Human --> Response
```

## Governance Considerations

- Source permissions should be evaluated before context is assembled.
- Tenant and role context should accompany the request.
- Sensitive output may require policy review or human review.
- Evidence should distinguish retrieved context, reasoning output and returned response.

## Product Boundaries

Medha performs retrieval and reasoning. MedhaOS governs access, output policy and evidence. Connected enterprise repositories remain systems of record.

## Related Documentation

- [Identity and access](../docs/identity-and-access.md)
- [Tenant isolation](../docs/tenant-isolation.md)
- [Auditability and evidence](../docs/auditability-and-evidence.md)
