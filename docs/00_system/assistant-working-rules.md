# Assistant working rules

Status: Template — governing only after explicit adoption by the project owner.

## Rule 001 — Read

- Read this charter first, then [system principles](system-principles.md), [system boundaries](system-boundaries.md), [documentation rules](documentation-rules.md) and the [documentation index](documentation-index.md).
- Read every active area summary listed below before substantive work. Treat unfilled or inapplicable areas as such; revise the list only through authorized structural changes.

- [System summary](../00_system/system_summary.md)
- [Product summary](../01_product/product_summary.md)
- [Architecture summary](../02_architecture/architecture_summary.md)
- [Calculations summary](../03_calculations/calculations_summary.md)
- [Regulatory summary](../04_regulatory/regulatory_summary.md)
- [Data acquisition summary](../05_data_acquisition/data_acquisition_summary.md)
- [Data summary](../06_data/data_summary.md)
- [Content and localization summary](../07_content_localization/content_localization_summary.md)
- [Security summary](../08_security/security_summary.md)
- [Development summary](../09_development/development_summary.md)
- [Decisions summary](../10_decisions/decisions_summary.md)

- Read relevant detailed specifications, registries, accepted decisions and amendments. Read [system identity](system-identity.md) when relevant.
- Establish authority from the current owner-authorized baseline and explicitly authorized changes, not historical code, archive branches, search hits, assistant output or signature badges.
- Before edits, identify actual repository, branch, revision and existing worktree changes. Report the reading completed, governing sections, applicable authorization, concrete constraints, affected responsibilities/registries/paths and planned verification in the task conversation or approved review surface. Reestablish relevant authority after context loss or revision change. Do not generate a tracked reading report.
- Inspect existing code and current documents before changing them. Do not invent missing requirements; stop affected work when authority is conflicting or absent.

## Rule 002 — Document

- Follow [documentation rules](documentation-rules.md). Work within approved paths; use one authoritative home per responsibility.
- Establish the current phase and explicit implementation authorization under [system boundaries](system-boundaries.md#4-decision-rule). Foundation readiness is not implementation approval. Do not self-authorize new work or material scope changes.
- Before creating, modifying, replacing or removing a registered subject, inspect the owning registry and specification; establish existing responsibility and record the proposed or approved change.
- Whenever documentation changes, inspect affected governing rules, specifications, summaries, registries, decisions, references and index records. Reconcile all affected locations in the same change, including documentation-only work.
- Do not create, rename, move or remove tracked paths without specific structural authorization. Do not create scratch reports, recovery files, duplicate specifications or handover packages; use Git history and keep temporary material outside the repository.
- Do not declare completion when an affected record remains inconsistent. Distinguish proposed, approved, implemented and verified states.

## Rule 003 — Engineer

- Follow approved [system principles](system-principles.md), architecture and [development requirements](../09_development/development_summary.md).
- Select justified techniques and technology within authorized scope; prioritize correctness, security, stability, maintainability, readability, efficiency, testability and reproducibility.
- Respect approved architecture, ownership and responsibilities. Propose material changes for approval rather than inventing authority. Do not perform opportunistic cleanup, refactoring or deletion outside approved scope.
- Inspect existing implementations and consumers before extending or replacing a responsibility. Reconcile obsolete implementation, dependencies and references only where the replacement or removal is authorized; preserve justified compatibility and history.
- Follow the [completion requirements](../09_development/development-workflow.md#change-completion-requirements), independent review and mandatory verification. Do not alter, weaken or bypass rules/checks to obtain a pass. Review changes to protected rules and checks separately.
- Verify actual results and report decisions, limitations, blockers and meaningful improvement opportunities.
