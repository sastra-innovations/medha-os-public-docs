# Human Accountability And Autonomy

MedhaOS supports a governance view of autonomy: AI assistance should operate
inside the current identity, access, tenancy, policy, privacy and evidence
boundaries supplied by their canonical authorities. It should not be presented
as unrestricted autonomous execution.

## Human Accountability

Humans remain accountable for decisions that affect risk, privacy, obligations, external communication or business operations. AI can assist with recommendations and draft actions, but sensitive steps should be reviewable and approval-controlled where required.

## Assistive To Bounded Autonomy

An autonomy ladder can be useful as a reference model:

| Level | Description | Governance expectation |
| --- | --- | --- |
| Assistive | AI provides information or suggestions. | User remains in direct control. |
| Draft action | AI prepares a proposed step. | Human reviews before execution. |
| Approval-controlled action | AI proposal proceeds after current policy and approval checks. | MedhaOS records governance history; Audit independently preserves the attributable receipt. |
| Bounded autonomy | Repeated low-risk actions may proceed inside defined limits. | Authority is constrained, observable and revocable. |

This table is a governance reference model, not a claim that every level is implemented.

## Risk-Based Review

Review thresholds may depend on action type, data class, tenant, requester role, external impact or operational risk. Higher-risk steps should require stronger review and clearer evidence.

## Revocation And Escalation

Authority should be revocable. Exceptions, policy conflicts or unusual workflow states should be escalated to accountable people or governance teams.

## Evidence-Driven Authority

Any increase in AI authority should be based on evidence, validation and operational confidence. MedhaOS remains pre-commercial and enterprise production validation is still required.

## Related Documentation

- [Controlled execution](controlled-execution.md)
- [Auditability and evidence](auditability-and-evidence.md)
- [Policy-aware workflow assistance](use-cases.md#policy-aware-workflow-assistance)
