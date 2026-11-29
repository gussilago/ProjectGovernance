# Interface registry

Status: Template — registry format only; no project records or implementation claimed.

## Scope

Logical contracts and concrete interfaces, not implied endpoints. Consult [creation rules](../creation-rules.md) and the [registry maintenance rules](../../00_system/documentation-rules.md#registry-maintenance) before changing a registered responsibility. No entries are asserted by this template.

## Column definitions

- **ID:** Stable, unique identifier; never reuse an identifier for a different responsibility.
- **Provider:** Owning provider.
- **Consumers:** Authorized consumers.
- **Purpose:** Principal responsibility and intended outcome.
- **Contract:** Version, capability, failure and compatibility reference.
- **Location:** Repository-relative path, external reference or explicitly unresolved.
- **Status:** Lifecycle state under the documentation rules; separate approval from implementation and verification.
- **References:** Links to governing requirements, related records and evidence.

## Registry

| ID | Provider | Consumers | Purpose | Contract | Location | Status | References |
| --- | --- | --- | --- | --- | --- | --- | --- |
