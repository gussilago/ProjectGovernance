# ProjectGovernance

Status: Reference overview — reusable documentation skeleton.

A lightweight, reusable project governance skeleton providing Markdown templates for documentation, architectural decisions, authorization, development standards, traceability and independent review.

## Purpose

This is a documentation-first structure for establishing project-specific rules, ownership, approvals and verification. It is not a development framework, runtime, or a prescribed technology stack. It does not contain compliance scripts, hooks, CI workflows or enforcement code and does not depend on any such toolkit.

The structure and general working rules are adapted from a reviewed snapshot of an existing project. Product requirements, actual decision history, technology choices, dates, evidence, project-specific policies and implementation have deliberately not been copied. The templates are unfilled where an owner must supply project-specific facts.

## Adopt the skeleton

1. Copy the files into a new project or an owner-controlled documentation repository. Keep one authoritative version of each rule.
2. Fill [system identity](docs/00_system/system-identity.md), [system boundaries](docs/00_system/system-boundaries.md) and [product scope](docs/01_product/product-scope.md). Record the actual owner, governing baseline, phase and authorized scope.
3. Review the [assistant working rules](docs/00_system/assistant-working-rules.md) and [documentation rules](docs/00_system/documentation-rules.md). Explicitly adopt or amend them; do not assume the template itself grants authority.
4. Retain applicable areas. Calculations, regulatory requirements, data acquisition and content/localization are optional; user experience, persistence and other specialist documents are applicable only if needed. Remove or mark inapplicable material through an authorized structural decision; reconcile the index, mandatory reading list, summaries and links.
5. Populate requirements and registries incrementally, before each authorized change. Keep proposals, approvals, implementation and verification distinct. Avoid filling unrelated future details merely to complete the skeleton.
6. Use [AGENTS.md](AGENTS.md) as the assistant entry point, [documentation index](docs/00_system/documentation-index.md) for navigation and [development workflow](docs/09_development/development-workflow.md) for completion requirements.

## Documentation areas

| Area | Responsibility |
| --- | --- |
| [00_system](docs/00_system/system_summary.md) | System identity, principles, boundaries and documentation governance. |
| [01_product](docs/01_product/product_summary.md) | Scope, requirements, capabilities and user experience. |
| [02_architecture](docs/02_architecture/architecture_summary.md) | Technical structure, responsibilities, dependencies and interfaces. |
| [03_calculations](docs/03_calculations/calculations_summary.md) | Optional domain computation, rules, contracts and verification. |
| [04_regulatory](docs/04_regulatory/regulatory_summary.md) | Optional external legal or regulatory requirements and versioned authority. |
| [05_data_acquisition](docs/05_data_acquisition/data_acquisition_summary.md) | Optional external source selection, retrieval, processing and monitoring. |
| [06_data](docs/06_data/data_summary.md) | Data ownership, contracts, entities, storage and lifecycle. |
| [07_content_localization](docs/07_content_localization/content_localization_summary.md) | Optional user-facing content, terminology, localization and editorial responsibility. |
| [08_security](docs/08_security/security_summary.md) | Threats, trust boundaries, protection and security verification. |
| [09_development](docs/09_development/development_summary.md) | Incremental workflow, coding, builds, Git, quality and evidence. |
| [10_decisions](docs/10_decisions/decisions_summary.md) | Decision authority, records, amendments and status reconciliation. |

## Authority and separation

The project owner decides what rules apply. This repository provides documentation, not enforcement. An implementing agent must not be able to change its own governing rules, approval evidence or independent review criteria without authorization. Keep authoritative policy in an owner-controlled write boundary, with appropriate permissions and independent review. A copied template or a separate repository alone is not a technical security boundary.

External enforcement tools may consume the adopted documentation, but must be maintained independently. They are not included here.

## Template status

No project-specific scope, stack, actual implementation, test results or decisions are asserted. Placeholder and template content is not implementation authorization. Adopt the rules and populate the actual requirements and approval records before using them as governing authority.
