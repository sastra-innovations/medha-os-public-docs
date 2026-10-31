# Identity And Access

Identity-aware access is a foundation for governed enterprise AI. MedhaOS is designed to evaluate AI requests in relation to actor identity, role, tenant, resource and action scope.

## Identity Before AI Access

An AI workflow should know who or what is making a request before context, tools, models or actions are made available. Identity may represent a user, service or workload at a conceptual level.

This documentation does not claim support for specific identity vendors or protocols. Integration choices depend on enterprise architecture and validation.

## Role-Based Permissions

Role-based access control helps map enterprise authority to AI workflow behavior. A role can influence:

- Which knowledge sources are available.
- Which tenant or workspace applies.
- Which actions can be proposed.
- Which actions require approval.
- Which evidence needs to be retained.

Identity and Action Access remain the canonical authorities for identity and
current access. MedhaOS consumes their current results to govern the AI
execution envelope. Connected enterprise systems still enforce their own data
and action controls.

## Resource And Action Scope

Identity alone is not enough. Requests should also carry resource scope and action intent. A user may be permitted to view a document but not approve it, or allowed to request a recommendation but not initiate a workflow action.

## Least Privilege

Least-privilege access means the workflow exposes only the data, context, model paths and actions needed for the task. MedhaOS is designed to support least-privilege evaluation around AI-assisted work.

## Zero Trust

Zero Trust treats every AI-assisted request—and every protected-context
assembly or dereference—as requiring current evaluation of identity, tenant,
resource, intended action, purpose and policy context. Network location, a
past conversation, a citation, a cache entry, a summary or a token should not
establish trust. This is an architectural principle, not a certification claim.

## Authentication, Authorization And Execution

Authentication confirms identity. Authorization evaluates what that identity can access or request. Execution is the actual operation performed by a connected enterprise system or SastraPDF after the applicable controls are satisfied.

Keeping those steps separate helps preserve accountability and avoids treating AI recommendations as direct execution authority.

## Related Documentation

- [Tenant isolation](tenant-isolation.md)
- [Policy and approvals](policy-and-approvals.md)
- [Controlled execution](controlled-execution.md)
- [Permission-aware knowledge access](../reference-patterns/permission-aware-knowledge-access.md)
