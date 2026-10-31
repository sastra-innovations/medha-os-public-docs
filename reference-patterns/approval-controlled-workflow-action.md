# Approval-Controlled Workflow Action

This conceptual reference pattern shows how a proposed AI-assisted action can pass through MedhaOS controls before a connected system or SastraPDF performs the operation.

## Conceptual Flow

1. A request or workflow event occurs.
2. Medha proposes an action.
3. Foundation authorities establish current identity, access, tenancy and
   policy; MedhaOS evaluates the resulting AI execution envelope.
4. MedhaOS creates an approval request when required.
5. A human approves, edits or rejects the proposed action.
6. A connected system or SastraPDF performs the approved action.
7. MedhaOS records decision and execution evidence.

```mermaid
flowchart TD
  Event["Request or workflow event"] --> Medha["Medha proposes action"]
  Medha --> Control["Foundation authority references + MedhaOS AI envelope"]
  Control --> Decision{"Approval required?"}
  Decision -->|Yes| Human["Human approves, edits or rejects"]
  Decision -->|No| Execute["Connected system or SastraPDF performs action"]
  Human -->|Approved or edited| Execute
  Human -->|Rejected| Evidence["Decision evidence"]
  Execute --> Evidence
```

## Governance Considerations

- A recommendation should not be treated as execution authority.
- Approval context should include policy result, source context and action risk.
- The requester and approver may need to be separate roles.
- Evidence should show what was proposed, approved and executed.

## Product Boundaries

Medha proposes the action. Foundation services retain identity, access, tenancy,
policy, privacy and Audit authority; MedhaOS controls the resulting AI permit,
approval and governance-evidence envelope. SastraPDF or a connected enterprise
system independently performs the approved operation.

## Related Documentation

- [Policy and approvals](../docs/policy-and-approvals.md)
- [Controlled execution](../docs/controlled-execution.md)
- [Human accountability and autonomy](../docs/human-accountability-and-autonomy.md)
