# Coding standards

Status: Template — governing only after explicit adoption by the project owner.

## Quality doctrine

Correctness, maintainability, security, stability, reliability, performance and verification. Handle invalid inputs, boundary cases and meaningful failure states; preserve approved behavior. Prefer cohesive responsibilities, clear interfaces, suitable abstraction and readable code. Measure performance when it matters.

## Code documentation

Document non-obvious decisions, contracts, invariants, units, ownership and failure behavior. Avoid redundant comments and reconcile stale documentation with approved changes.

## Code organization

Inspect actual implementation, consumers and dependencies before changing responsibilities. Do not perform unauthorized cleanup, refactoring, replacement or removal. When a replacement is approved, remove verified obsolete implementations and references coherently while preserving required compatibility, migrations and history.

## Concurrency

Where applicable, specify ownership, synchronization, cancellation, resource lifetime and deterministic behavior; verify relevant failure cases.

## Configuration handling

Separate configuration from code where appropriate; validate configuration and keep secrets outside tracked files. Respect approved environment boundaries.

## Dependency usage

Use justified dependencies; review version, license, security, provenance and transitive impact. Follow architecture approval and registry requirements.

## Error handling

Make failures explicit; preserve relevant context without exposing sensitive data. Do not suppress errors or fabricate success.

## Responsibility separation

Maintain approved ownership, interfaces and dependencies; do not introduce parallel implementations or cross-boundary coupling without authorization.
