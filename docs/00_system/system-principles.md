# System principles

Status: Template — governing only after explicit adoption by the project owner.

## Product principles

- Correctness before convenience: preserve material requirements, dependencies and exceptions. Expose unsupported conditions instead of fabricating results.
- Clear scope, explicit ownership and accurate communication of limitations. Accessibility and simplicity where user-facing.
- Use authoritative sources where external facts or rules matter; distinguish source acquisition, interpretation and verification. Make assumptions and uncertainty explicit.
- Minimize unnecessary data collection, persistence and exposure; do not claim anonymity or compliance without evidence.

## Engineering principles

- Fit-for-purpose engineering: choose justified technologies and techniques for each responsibility. Existing code is evidence, not proof of optimality or authority.
- Prioritize correctness, security, stability, maintainability, readability, efficiency, testability and reproducibility.
- Explicit ownership, cohesive responsibilities, clear interfaces and dependency boundaries. Distinguish logical separation from enforceable privilege boundaries.
- Incremental documentation first: establish foundation and scope; specify exact requirements and verification for each selected increment. Reconcile implementation and documents in the same change.
- Repository integrity: one authoritative specification per responsibility; approved changes only; remove obsolete implementation only when authorized and justified.
- Verify actual behavior and cross-system consequences with independently reviewable evidence and deterministic checks where feasible.
- Human decision authority: independent engineering judgment within delegated scope; material changes to scope, architecture, technology or ownership require applicable approval.

See [architecture](../02_architecture/architecture_summary.md), [development](../09_development/development_summary.md) and [security](../08_security/security_summary.md).
