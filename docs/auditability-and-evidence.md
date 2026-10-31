# Auditability And Evidence

Auditability in MedhaOS means preserving enough decision context to support
investigation, review and accountability without treating operational logs as
proof that an owner effect occurred. It should not be interpreted as a
regulatory certification claim.

## Three Distinct Histories

- **MedhaOS governance journal:** append-only history of AI permits, budgets,
  fences, admissions, promotions, limitations, revocations, rollbacks and
  reconciliation. It is not the system of record for identity, policy,
  tenancy, privacy or the domain effect.
- **Audit authority:** independently preserves immutable attributable receipts,
  integrity checkpoints, gap/impairment linkage and controlled export evidence.
  It does not rewrite the originating owner result.
- **Operational telemetry:** traces, metrics, provider signals and diagnostics
  that help operate the platform. They can aid investigation but are neither an
  owner receipt nor proof that the audit history is complete.

## Evidence Areas

Governed AI workflows may need evidence for:

- Request identity.
- Tenant or workspace context.
- Requested resource and action.
- Data classification.
- Policy result.
- Model-path decision.
- Approval outcome.
- Proposed action versus executed operation.
- Connected system response.
- Error, exception or escalation path.

## Proposed And Executed Action Distinction

Medha may propose an action. Foundation authorities establish the current
identity, access, placement, policy and privacy facts; MedhaOS evaluates the
AI execution envelope. A human reviewer may approve, edit or reject. A
connected enterprise application or SastraPDF performs the actual operation.
Audit evidence should preserve that distinction so reviewers can see what was
recommended and what actually happened.

## Correlation And Traceability

Traceability helps connect an AI request to the relevant policy decision, approval event, model-path boundary and workflow result. The exact evidence model depends on deployment design and enterprise requirements.

## Human Decision Records

When human approval is required, the record should capture who reviewed the action, what context was available and what decision was made. This supports accountability without implying that every record has a certification status.

## Related Documentation

- [Observability](observability.md)
- [Policy and approvals](policy-and-approvals.md)
- [Audit-supported AI decisions](use-cases.md#audit-supported-ai-decisions)
