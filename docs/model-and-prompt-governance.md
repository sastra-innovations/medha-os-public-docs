# Model And Prompt Governance

MedhaOS governs approved model paths and controlled instructions for enterprise AI workflows. This page distinguishes Medha's reasoning-oriented routing from MedhaOS model-route governance.

## Approved Model Paths

An approved model path is a permitted route for a given task, data class, tenant, deployment boundary or policy context. Approval may depend on privacy requirements, organization policy, data sensitivity, cost, latency, capability and deployment constraints.

Medha evaluates task suitability and performs reasoning-oriented model selection or routing. MedhaOS governs which model paths, providers, deployment boundaries and data-handling rules are permitted. Medha selects within the boundaries permitted by MedhaOS.

## Prompt Governance

Prompt governance can include controlled instruction templates, review processes, versioning concepts and policy checks. The goal is to reduce unmanaged instruction changes in sensitive workflows.

This repository does not claim automated prompt safety guarantees or universal model-risk prevention.

## Data-Class Restrictions

Different data classes may require different model-path permissions. For example, public content, internal business documents and sensitive personal data may have different routing and approval requirements.

For an approved external path, EdgeGuard prepares the minimum permitted
representation and applies redaction, generalisation, tokenisation or
pseudonymisation when required by current authority. The external route never
receives a standing right to the protected source, and its result is validated
before any current-authority re-evaluation and controlled rehydration inside
the originating boundary.

## Evidence And Observability

Model-path decisions and prompt-template versions may need to appear in audit and observability records so reviewers can understand which boundary applied to a workflow.

## Related Documentation

- [Governance capabilities](governance-capabilities.md)
- [Privacy and data boundaries](privacy-and-data-boundaries.md)
- [Governed model routing](../reference-patterns/governed-model-routing.md)
