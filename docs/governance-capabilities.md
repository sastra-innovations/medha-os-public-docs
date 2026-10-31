# Governance Capabilities

This page summarizes MedhaOS public capability and design areas. The descriptions are conceptual and conservative; they should not be read as a production deployment claim or a public roadmap.

## Capability Matrix

| Capability area | Purpose | Enterprise relevance | Conceptual behavior | Product boundary | Status wording |
| --- | --- | --- | --- | --- | --- |
| Identity-aware access | Tie AI requests to an accountable actor. | Reduces anonymous or ambiguous AI use. | Requests carry current identity and assurance references into AI control decisions. | Identity is canonical; MedhaOS consumes it for the AI envelope. | Designed for governed evaluation. |
| RBAC | Map roles to permitted resources and actions. | Helps align AI use with job duties and authority. | Current access results influence context, tools and allowed actions. | Action Access is canonical; connected apps enforce their own records; MedhaOS consumes the result. | Subject to enterprise validation. |
| Tenant isolation | Keep tenant, workspace or operating-domain context separated. | Supports multi-tenant and business-unit boundaries. | Tenant context scopes data, memory, workflow state and policy. | Tenancy is canonical; MedhaOS fences the AI execution route; deployment design affects isolation strength. | Designed to support tenant isolation. |
| Policy evaluation | Decide whether a request or action is allowed, denied, escalated or approval-gated. | Makes governance explicit and repeatable. | Policies are evaluated against identity, tenant, data class, model path and action risk. | Policy is canonical; MedhaOS evaluates its AI-specific envelope rather than owning the policy record. | Conceptual control area. |
| Approval controls | Keep humans accountable for sensitive steps. | Supports review of risky, external or high-impact actions. | A proposed step can be routed for approval with context and evidence. | MedhaOS controls approval boundaries; people approve, edit or reject. | Designed for approval-controlled workflows. |
| Privacy boundaries | Minimize and scope sensitive data exposure. | Supports enterprise data-handling requirements. | Data classification, context scoping and minimization patterns can shape model interaction. | Privacy is canonical; EdgeGuard and MedhaOS enforce the resulting AI path. | Conceptual design area. |
| Auditability | Preserve reviewable decision context. | Helps investigation, governance review and accountability. | Records can include requester, policy result, approval event and action distinction. | MedhaOS keeps governance history; Audit independently owns immutable receipts. This is not a certification claim. | Subject to validation. |
| Observability | Provide operational visibility into AI governance behavior. | Helps teams harden and monitor workflows. | Events may cover requests, policy decisions, approvals, model paths, errors and exceptions. | MedhaOS provides governance observability; operational tooling is deployment-specific. | Conceptual design area. |
| Prompt governance | Control instructions used in governed workflows. | Reduces uncontrolled prompt variation in sensitive processes. | Templates, reviews and versioning can constrain instruction paths. | MedhaOS governs prompts; Medha performs reasoning inside approved context. | Conceptual control area. |
| Approved model-path controls | Govern where data and tasks may be routed. | Helps align model use with privacy, deployment and business constraints. | Policies allow or deny model paths based on context and data class. | MedhaOS governs permitted paths; Medha performs task-aware selection within them. | Designed for governed model routing. |
| Controlled execution | Put controls around tool or workflow actions. | Helps avoid unmanaged AI-triggered operations. | Recommendations can pass through permission, policy and approval checks before execution. | MedhaOS controls boundaries; connected systems or SastraPDF perform operations. | Conceptual control area. |
| Human oversight | Keep people accountable for judgment and risk. | Supports review, escalation and exception handling. | Human review can be required by policy, action type or data sensitivity. | MedhaOS routes oversight; the accountable person remains responsible. | Designed for human-in-the-loop patterns. |
| Private and hybrid governance | Apply governance across enterprise-controlled and approved external boundaries. | Supports sensitive data and deployment requirements. | Data boundaries and model-path policies can differ by environment. | MedhaOS governs allowed paths; deployment architecture is organization-specific. | Conceptual reference area. |

## Related Documentation

- [Identity and access](identity-and-access.md)
- [Policy and approvals](policy-and-approvals.md)
- [Privacy and data boundaries](privacy-and-data-boundaries.md)
- [Model and prompt governance](model-and-prompt-governance.md)
- [Private and hybrid governance](private-hybrid-governance.md)
