# Glossary

This glossary defines public MedhaOS terminology at a conceptual level. Definitions avoid implementation details and do not imply certification.

| Term | Definition |
| --- | --- |
| MedhaOS | Sastra Innovations' enterprise AI governance and control plane for accountable workflows. It consumes canonical Foundation authority to govern AI permits, budgets, routes, autonomy, promotion, rollback and governance history; it does not replace Foundation or business owners. |
| Medha | Sastra's proprietary multi-model reasoning and orchestration engine for context-aware enterprise workflows. |
| SastraPDF | Sastra's document intelligence and workflow platform for document ingestion, extraction, review, transformation and governed document actions. |
| Identity-aware access | AI access that considers the requesting user, service or workload identity before context, tools, models or actions are available. |
| RBAC | Role-based access control; a permission model that maps roles to allowed resources and actions. |
| Tenant isolation | Separation of tenant, workspace or operating-domain data, context, memory, workflow state and evidence boundaries. |
| Policy enforcement | Evaluation of requests or proposed actions against rules that may allow, deny, escalate or require approval. |
| Approval control | Human review of sensitive proposed actions before execution by a connected system or SastraPDF. |
| Governed execution | Execution that occurs inside identity, tenant, policy, approval and evidence boundaries. |
| Auditability | Independent preservation of attributable receipts, integrity linkage and recovery context needed for review, investigation and accountability. Operational telemetry is not audit proof. |
| Observability | Operational visibility into requests, policy decisions, approvals, model-path decisions, workflow actions, errors and exceptions. |
| Prompt governance | Control, review and versioning concepts for instructions used in governed AI workflows. |
| Model governance | Controls around approved model paths, providers, deployment boundaries and data-handling rules. |
| Human accountability | The principle that accountable people remain responsible for sensitive or high-impact decisions. |
| Bounded autonomy | Limited AI-assisted automation inside defined authority, policy, approval, revocation and evidence boundaries. |
| EdgeGuard | The Sastra boundary that classifies and minimises protected material, controls egress, creates purpose-scoped tokenised/pseudonymised representations where required, validates returns and permits rehydration only inside the original authorised custody boundary. |
| Governed external memory | Source-linked, permission-filtered continuity and knowledge context retained outside a model under its originating custody, privacy, purpose and retention controls. It is not a standing access grant. |
| Bounded private intelligence | Scope-local derived intelligence, such as a candidate, adapter or retrieval representation, evolved only from material permitted in that scope. It does not become a global corpus or cross-scope asset by default. |
| Decision-debt candidate | A Medha intelligence object that identifies an unresolved decision, missing evidence, conflict, risk or follow-up. It is not an approval, waiver, deferral or accountable business decision. A Policy rule may require its routing; Decision independently admits any accountable case. |
| Private deployment | A deployment pattern where selected components operate inside enterprise-controlled boundaries. |
| Hybrid deployment | A deployment pattern that combines enterprise-controlled components with approved external model or service paths. |
| Data residency | Requirements or policies concerning where data is processed or stored. |
| Zero Trust | A security philosophy that treats access as continuously evaluated rather than implicitly trusted by network location alone. |

## Related Documentation

- [Overview](overview.md)
- [Privacy and data boundaries](privacy-and-data-boundaries.md)
- [Model and prompt governance](model-and-prompt-governance.md)
