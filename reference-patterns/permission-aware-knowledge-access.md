# Permission-Aware Knowledge Access

This conceptual reference pattern shows how MedhaOS can govern enterprise knowledge access before and after Medha reasons over permitted context.

## Conceptual Flow

1. Authenticate the requester and establish current tenant, purpose and action context.
2. Obtain the source owner's current access result; do not infer it from a Goal,
   workstream, conversation, citation, cache entry, summary or saved context.
3. Scope permitted knowledge and assemble only the minimum current material.
4. Re-evaluate access whenever protected context is assembled or dereferenced.
5. Medha retrieves and reasons over the permitted context.
6. MedhaOS evaluates the AI output/action envelope.
7. Route to human review where required.
8. Return a non-enumerating traceable response: denied sources reveal no title,
   snippet, semantic summary, inferred content or existence.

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

- Source permissions should be evaluated before context is assembled and again
  at every protected-source dereference.
- Tenant and role context should accompany the request.
- Revocation, policy/purpose change, Space or tenant switch, expiry, and failed
  step-up fence the next use immediately.
- Sensitive output may require policy review or human review.
- Evidence should distinguish retrieved context, reasoning output and returned response.

## Product Boundaries

Medha performs retrieval and reasoning. Source owners, Identity, Action Access,
Tenancy, Policy and Privacy retain their canonical authority; MedhaOS governs
the AI execution envelope from those current results. Connected enterprise
repositories remain systems of record.

## Related Documentation

- [Identity and access](../docs/identity-and-access.md)
- [Tenant isolation](../docs/tenant-isolation.md)
- [Auditability and evidence](../docs/auditability-and-evidence.md)
