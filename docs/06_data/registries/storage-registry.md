# Storage registry

Status: Template — registry format only; no project records or implementation claimed.

## Scope

Actual or proposed physical storage and mappings. Consult [persistence design](../persistence-design.md) and the [registry maintenance rules](../../00_system/documentation-rules.md#registry-maintenance) before changing a registered responsibility. No entries are asserted by this template.

## Column definitions

- **ID:** Stable, unique identifier; never reuse an identifier for a different responsibility.
- **Owner:** Responsible project, module, person or defined responsibility.
- **Purpose:** Principal responsibility and intended outcome.
- **Mapping:** Entities/fields and physical location.
- **Lifecycle:** Access, retention, migrations and disposal.
- **Status:** Lifecycle state under the documentation rules; separate approval from implementation and verification.
- **Evidence:** Actual revision, test run, review or other reproducible evidence; use Not run/TBD where absent.

## Registry

| ID | Owner | Purpose | Mapping | Lifecycle | Status | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
