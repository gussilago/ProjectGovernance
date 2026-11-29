# Creation rules

Status: Template — governing only after explicit adoption by the project owner.

## Class creation rules

Inspect the [class registry](registries/class-registry.md), approved projects/modules and actual consumers before introducing a meaningful type. Justify separate responsibility; prefer suitable language constructs over unnecessary classes. Record proposed or approved types before implementing them; register only what the selected increment needs. Distinguish conceptual types from actual declarations, and reconcile replacement/removal in both directions.

## Dependency approval rules

Inspect the [dependency registry](registries/dependency-registry.md). Establish purpose, ownership, version, alternatives, license/security and transitive/build risks as applicable; obtain required approval and reconcile actual declarations and evidence.

## Interface creation rules

Inspect the [interface registry](registries/interface-registry.md) and [interface contracts](integrations/interface-contracts.md). Justify separate contract; specify provider, consumer, semantic ownership, permitted capability, side effects, lifetime, version and failure behavior before implementation.

## Module creation rules

Inspect the [module registry](registries/module-registry.md) and existing architecture. Justify independent responsibility and boundaries; register owning project, consumers, dependencies and location. Logical ownership does not establish privilege isolation.

## Project creation rules

Inspect the [project registry](registries/project-registry.md) and existing structure. Document responsibility, ownership, modules, dependencies, technology rationale and location; obtain applicable architecture and path approval.

All creation, replacement, relocation and removal remains subject to [documentation rules](../00_system/documentation-rules.md), [system boundaries](../00_system/system-boundaries.md) and same-change registry reconciliation.
