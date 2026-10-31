# Policy And Approvals

MedhaOS is designed to evaluate the AI execution envelope against current
Foundation identity, access, tenancy, privacy, model-path and action-policy
references. Sensitive workflow steps can be routed for human approval before
execution.

## Policy Evaluation

Policy evaluation determines what should happen next. Conceptual outcomes include:

- Allow the request or proposed action.
- Deny the request or proposed action.
- Require human approval.
- Escalate to a different reviewer or process.

This repository does not claim a public policy language, public policy SDK or regulatory-control catalog.

## Approval-Controlled Workflows

Approval controls are useful when AI assistance touches sensitive data, external communication, contractual obligations, financial impact, regulated processes or high-risk workflow actions.

An approval request should include enough context for a reviewer to understand:

- The requester and tenant.
- The proposed action.
- The reason for approval.
- The relevant policy result.
- The source context or evidence.
- The connected system that would perform the operation.

## Separation Of Requester And Approver

Some workflows may require the requester and approver to be different people or roles. That separation is a governance design pattern, not a claim that every workflow uses the same approval model.

## Escalation And Exceptions

Policies can route unclear or high-risk cases to escalation. Exception handling should be explicit, reviewable and recorded so governance teams can understand why a decision was made.

## Decision Evidence

Policy and approval decisions should preserve reviewable evidence such as actor identity, tenant context, policy result, approval status and the distinction between a proposed action and an executed operation.

## Decision Debt And Accountable Cases

Medha may detect an unresolved decision, explain missing evidence or conflict,
estimate risk or urgency, and prepare a decision brief. That is a
decision-debt candidate, not an approval, waiver, deferral, or completed
business decision.

Naming a resolver, due/review posture, or material consequence does not itself
turn a Medha candidate into an accountable Decision case. A current Policy rule
may require a routing request at that threshold. The canonical Decision
authority independently admits, denies, holds or links the revision-pinned
case; only an admitted case owns its accountable resolver, due/review posture,
decision record, signatory assertion, appeal and receipt. Policy and Action
Access retain the rule, quorum, segregation and current eligibility. MedhaOS
governs only the AI execution envelope around assistance; the receiving
business owner retains the consequential effect. Organisation-specific ageing,
delegation and escalation rules are Policy/Decision configuration, not an
implicit Medha lifecycle.

## Related Documentation

- [Controlled execution](controlled-execution.md)
- [Human accountability and autonomy](human-accountability-and-autonomy.md)
- [Approval-controlled workflow action](../reference-patterns/approval-controlled-workflow-action.md)
