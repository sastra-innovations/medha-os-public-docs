# Conceptual Architecture

MedhaOS is documented here as a conceptual control layer for governed AI workflows. This page describes public control flow without exposing internal services, network topology, private endpoints, schemas or security-sensitive implementation details.

## Public Control Flow

1. An authenticated request enters the governed workflow.
2. Foundation authorities establish current identity, access, tenant placement,
   policy, privacy and operating context.
3. MedhaOS evaluates the AI execution envelope against those current authority
   references; it does not become their system of record.
4. Permitted context and model-path boundaries are established.
5. Medha performs reasoning inside permitted boundaries.
6. Medha returns a response, recommendation or proposed action.
7. MedhaOS determines whether approval, denial, escalation or additional review is required.
8. A connected enterprise system or SastraPDF performs the approved operation.
9. MedhaOS records its governance history; Audit independently preserves the
   attributable receipt, while observability remains operational telemetry.

```mermaid
flowchart TD
  Request["Authenticated request"] --> Identity["Identity and tenant context"]
  Identity --> Policy["Foundation access, tenancy, policy and privacy decisions"]
  Policy --> Boundaries["MedhaOS AI permit and model-path boundaries"]
  Boundaries --> Medha["Medha reasoning"]
  Medha --> Proposal["Response or proposed action"]
  Proposal --> Decision{"MedhaOS control decision"}
  Decision -->|Allow| Execute["Connected system or SastraPDF executes"]
  Decision -->|Approval required| Human{"Reviewer decision"}
  Decision -->|Deny or escalate| Evidence["Governance history, Audit receipt and telemetry"]
  Human -->|Approve or edit| Execute
  Human -->|Reject or escalate| Evidence
  Execute --> Evidence
```

The diagram is conceptual and vendor-neutral. It does not describe actual infrastructure topology, ports, hostnames, private endpoints, credentials, storage schemas or proprietary control internals.

## Governance Boundary

MedhaOS does not replace Medha's reasoning layer or Foundation authority. It
enforces the AI-specific permit, budget, route, autonomy, promotion and
revocation boundaries using current identity, access, tenancy, policy and
privacy decisions before and after reasoning.

MedhaOS also does not replace connected enterprise systems. Those systems retain ownership of business records and operations. MedhaOS provides the control and evidence boundaries that help AI-assisted workflows remain accountable.

## Related Documentation

- [Product boundaries](product-boundaries.md)
- [Policy and approvals](policy-and-approvals.md)
- [Controlled execution](controlled-execution.md)
- [Permission-aware knowledge access](../reference-patterns/permission-aware-knowledge-access.md)
