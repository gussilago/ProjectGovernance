# Documentation rules

Status: Template — governing only after explicit adoption by the project owner.

## 1. Locate and establish authority before editing

1. Follow [assistant working rules](assistant-working-rules.md); read applicable index records, summaries, existing specifications, registries and accepted decisions.
2. Identify the owning documentation area and existing path, overlap, affected consumers and cross-area dependencies.
3. Establish what is approved, proposed, unresolved, historical and implemented. Existing text or code alone does not establish approval.
4. Obtain required material, ownership and structural approval before implementation; record proposed changes in the owning registry.
5. Update every affected authoritative location and reconcile implementation and verification in the same change. A documentation-only change requires the same impact assessment.
6. Stop affected work when required authority is missing or inconsistent. Do not silently defer known documentation impacts.

## 2. Structural ownership

- The [documentation index](documentation-index.md) is the authoritative path and section responsibility map. Specific authorization is required to add, move, rename or delete tracked paths; index registration alone is not authorization.
- Each detailed requirement has exactly one authoritative home. Summaries link to details; do not independently maintain copies. Keep system-wide constraints in system documents and specialist requirements in their owning area.
- Separate documents and directories only for distinct responsibilities, authority, maintenance cycles, independently consumed contracts or registries. Consolidate related topics under headings; no speculative empty directories except approved record locations.
- Do not create tracked progress reports, recovery points, handover packages, scratch material or duplicate versions. Use Git history; temporary material belongs outside the repository.
- Preserve approved numbering, names and locations unless explicitly authorized to change them.

## 3. Common document format

Use Markdown, one H1, a status statement immediately below the title, descriptive headings and consistent terminology. Use must/must not for requirements, should for recommendations and may for options. Use relative links and tables for structured inventories. Do not create empty sections merely to imitate a template.

| Document kind | Required structure |
| --- | --- |
| Primary summary | Title, status, concise governing principles by responsibility, authoritative links, unresolved matters. |
| Detailed specification | Title, status, purpose/scope, requirements, dependencies/references, verification or acceptance criteria where relevant. |
| Registry | Title, status, scope, column definitions, contiguous table with stable identities, ownership, status and references. |
| Decision or amendment | Title, status, authority/date, decision/change, rationale, scope, affected authorities, implementation/verification and supersession. |
| Placeholder | Explicit unfilled marker; no invented requirements. |
| Reference overview | Title, status, concise explanation and links to authority. |

### Registry maintenance

- Define scope, columns and stable unique identifiers; qualify identity by owner, version or another defined dimension where necessary. Never reuse retired IDs.
- Inspect owning specification and registry before a registered subject changes; reuse existing responsibility when appropriate. Register proposed or approved changes before implementation.
- Distinguish approval from implementation and verification. Use Proposed, Approved, Implemented, Verified, Deprecated, Superseded, Removed or other explicitly defined status; record actual evidence. Never register invented implementation as existing.
- Reconcile in both directions: each relevant implementation object has a correct record, and each implemented record corresponds to an actual object. Include renames, replacements, deletions, consumers and references.
- Use one consistent contiguous table per record kind; separate tables within a shared registry when justified. Retain historical evidence without treating it as active authority.

## 4. Status and traceability

Specify status and authority in every governing document and record. An accepted decision does not establish implementation, and implementation does not establish verification. Record the actual scope, revision and evidence. Superseded authority is historical only. An unresolved placeholder does not permit inferred requirements.

## 5. Index registry and maintenance

Represent every tracked file and directory exactly once; record section anchors for owned topics. Record kind, responsibility, reading classification and status. Update paths, headings, ownership, links and classifications in the same authorized change. The index's own navigation headings need not be topic rows.

## 6. Continuous documentation lifecycle

Maintain documentation incrementally. Specify the selected authorized increment sufficiently before implementation; do not exhaustively design unrelated future functionality. Reconcile all affected specifications, summaries and registries as implementation and evidence become available. Preserve history through stable decision records and Git.

## 7. Completion checks

Inspect the actual diff, paths, index entries, headings/links, contiguous tables, unique IDs and cross-registry references. Reconcile approval, implementation and evidence in both directions. Report missing authority, failed or unavailable checks and unresolved items. Follow [development workflow](../09_development/development-workflow.md#change-completion-requirements).
