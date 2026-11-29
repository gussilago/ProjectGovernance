# Entity registry

Status: Template — registry format only; no project records or implementation claimed.

## Scope

Logical data entities, not automatically tables or classes. Consult [entity creation rules](entity-creation-rules.md) and the [registry maintenance rules](../../00_system/documentation-rules.md#registry-maintenance) before changing a registered responsibility. No entries are asserted by this template.

## Column definitions

- **ID:** Stable, unique identifier; never reuse an identifier for a different responsibility.
- **Owner:** Responsible project, module, person or defined responsibility.
- **Purpose:** Principal responsibility and intended outcome.
- **Identity:** Logical identifier/invariants.
- **Fields:** Data dictionary references.
- **Relationships:** Registered related entities.
- **Status:** Lifecycle state under the documentation rules; separate approval from implementation and verification.
- **References:** Links to governing requirements, related records and evidence.

## Registry

| ID | Owner | Purpose | Identity | Fields | Relationships | Status | References |
| --- | --- | --- | --- | --- | --- | --- | --- |
