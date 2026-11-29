# Dependency registry

Status: Template — registry format only; no project records or implementation claimed.

## Scope

Technical dependencies, direct and material transitive dependencies where relevant. Consult [creation rules](../creation-rules.md) and the [registry maintenance rules](../../00_system/documentation-rules.md#registry-maintenance) before changing a registered responsibility. No entries are asserted by this template.

## Column definitions

- **ID:** Stable, unique identifier; never reuse an identifier for a different responsibility.
- **Owner:** Responsible project, module, person or defined responsibility.
- **Purpose:** Principal responsibility and intended outcome.
- **Version:** Approved/resolved version or constraint.
- **License/security:** License, risk and provenance review.
- **Consumers:** Registered consumers.
- **Status:** Lifecycle state under the documentation rules; separate approval from implementation and verification.
- **Evidence:** Actual revision, test run, review or other reproducible evidence; use Not run/TBD where absent.

## Registry

| ID | Owner | Purpose | Version | License/security | Consumers | Status | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
