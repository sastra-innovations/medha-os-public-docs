# Controlled Execution

Controlled execution means AI-assisted actions pass through identity, permission, policy and approval boundaries before an enterprise operation is performed.

## Recommendation Versus Execution

Medha may recommend or propose an action. Foundation authorities establish the
current identity, access, tenant, policy and privacy facts; MedhaOS evaluates
and enforces the resulting AI execution envelope. An accountable person may
approve, edit or reject sensitive actions. The connected enterprise application
or SastraPDF independently performs the actual operation.

This separation prevents a recommendation from being treated as direct execution authority.

## Permission And Policy Evaluation

Before a proposed action proceeds, MedhaOS can conceptually evaluate:

- Who requested the action.
- Which tenant or workspace applies.
- Whether the user or service has the required role.
- Whether policy allows, denies, escalates or approval-gates the action.
- Whether the action touches sensitive data.
- Which connected system would execute the operation.

## Approval-Controlled Actions

Approval is appropriate when workflow risk, data sensitivity, external impact or organizational policy requires human accountability. The reviewer should receive enough context to approve, edit, reject or escalate.

## Execution Evidence

Evidence should distinguish the proposal, control decision, approval event and actual operation. This helps teams investigate what was recommended, what was permitted and what was executed.

## Exceptions And Safety Design

Retry, exception, escalation and emergency stop concepts are production design considerations. This repository does not claim that every control is generally available or enterprise validated.

## Related Documentation

- [Policy and approvals](policy-and-approvals.md)
- [Human accountability and autonomy](human-accountability-and-autonomy.md)
- [Approval-controlled workflow action](../reference-patterns/approval-controlled-workflow-action.md)
