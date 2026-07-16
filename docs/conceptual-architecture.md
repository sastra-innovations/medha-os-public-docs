# Conceptual Architecture

MedhaOS is documented here as a conceptual control layer for governed AI workflows. This page describes public control flow without exposing internal services, network topology, private endpoints, schemas or security-sensitive implementation details.

## Public Control Flow

1. An authenticated request enters the governed workflow.
2. Identity, tenant, role and operating context are established.
3. MedhaOS evaluates authorization and policy.
4. Permitted context and model-path boundaries are established.
5. Medha performs reasoning inside permitted boundaries.
6. Medha returns a response, recommendation or proposed action.
7. MedhaOS determines whether approval, denial, escalation or additional review is required.
8. A connected enterprise system or SastraPDF performs the approved operation.
9. MedhaOS records audit and observability evidence around the decision path.

```mermaid
flowchart TD
  Request["Authenticated request"] --> Identity["Identity and tenant context"]
  Identity --> Policy["Authorization and policy evaluation"]
  Policy --> Boundaries["Permitted context and model-path boundaries"]
  Boundaries --> Medha["Medha reasoning"]
  Medha --> Proposal["Response or proposed action"]
  Proposal --> Decision{"MedhaOS control decision"}
  Decision -->|Allow| Execute["Connected system or SastraPDF executes"]
  Decision -->|Approval required| Human{"Reviewer decision"}
  Decision -->|Deny or escalate| Evidence["Audit and observability evidence"]
  Human -->|Approve or edit| Execute
  Human -->|Reject or escalate| Evidence
  Execute --> Evidence
```

The diagram is conceptual and vendor-neutral. It does not describe actual infrastructure topology, ports, hostnames, private endpoints, credentials, storage schemas or proprietary control internals.

## Governance Boundary

MedhaOS does not replace Medha's reasoning layer. It governs which identity, tenant, context, policy, model path and approval boundaries apply before and after reasoning.

MedhaOS also does not replace connected enterprise systems. Those systems retain ownership of business records and operations. MedhaOS provides the control and evidence boundaries that help AI-assisted workflows remain accountable.

## Related Documentation

- [Product boundaries](product-boundaries.md)
- [Policy and approvals](policy-and-approvals.md)
- [Controlled execution](controlled-execution.md)
- [Permission-aware knowledge access](../reference-patterns/permission-aware-knowledge-access.md)
