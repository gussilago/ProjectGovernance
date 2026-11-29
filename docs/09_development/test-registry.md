# Test registry

Status: Template — registry format only; no project records or implementation claimed.

## Scope

Independently identifiable tests or coherent test groups; no passing result without actual evidence. Consult [testing and verification](testing-and-verification.md) and the [registry maintenance rules](../00_system/documentation-rules.md#registry-maintenance) before changing a registered responsibility. No entries are asserted by this template.

## Column definitions

- **ID:** Stable, unique identifier; never reuse an identifier for a different responsibility.
- **Kind:** Unit, integration, contract, regression or other test type.
- **Subject:** Registered requirement or responsibility.
- **Purpose:** Principal responsibility and intended outcome.
- **Cases / acceptance:** Expected results and test-case references.
- **Location:** Repository-relative path, external reference or explicitly unresolved.
- **Result:** Not run, passed, failed, blocked or N/A.
- **Evidence:** Actual revision, test run, review or other reproducible evidence; use Not run/TBD where absent.

## Registry

| ID | Kind | Subject | Purpose | Cases / acceptance | Location | Result | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
