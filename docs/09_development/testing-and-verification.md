# Testing and verification

Status: Template — governing only after explicit adoption by the project owner.

## Testing strategy

Select tests appropriate to the authorized increment: unit, boundary, contract, independent reference, integration, performance, property-based and regression tests where justified. Use suitable test data and preserve privacy. Test meaningful failure and unsupported states, not merely successful compilation.

## Technical verification

### Automated quality checks

Record required checks, exact commands, execution environments, acceptance conditions and actual evidence. Use deterministic checks where feasible and independently review material semantic judgments. Missing or failing required checks block acceptance. Do not disable or weaken checks, alter protected policy or substitute an agent assertion for evidence. Changes to checks themselves require separate applicable approval and review.

Unfilled — project-specific commands, tooling and required checks. This documentation repository does not install or enforce hooks.

### Dependency verification

Review actual declarations, resolved versions, provenance, relevant licenses, security and consumer impact.

### Implementation verification

Compare actual implementation against approved requirements, contracts and failure behavior; verify the exact candidate revision. Identify what was not tested.

### Registry verification

Compare actual registered objects and implemented records in both directions, including replacements and removals. Check reference targets and statuses.

### Verification evidence

Record commands, outcomes, revision, relevant environment, review authority and limitations in the approved evidence surface. Distinguish Not run, Passed, Failed, Blocked and N/A. A test definition is not proof of a passing run.
