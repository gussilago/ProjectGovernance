# Git workflow

Status: Template — governing only after explicit adoption by the project owner.

## Branch rules

Identify the intended branch and head before changes. Follow the owner's authorized workflow; check for intervening updates before publication and reconcile instead of overwriting. Require independent review for substantial increments and passing mandatory checks before acceptance. Where configured, protect acceptance branches and required checks; keep approval and enforcement outside the implementing agent's authority. Bind reviews and checks to the candidate revision. If technical protection is absent, apply the approved manual gate and disclose the limitation.

Unfilled — record approved branch strategy, reviewer roles and actual protections.

## Commit rules

Keep changes coherent, with meaningful messages, relevant evidence and same-change reconciliation. Verify diff, paths, references and applicable tests; exclude secrets, private data and temporary reports. Do not create recovery packages or duplicate tracked versions.

## Change history

Preserve prior decisions, recovery points and meaningful history. Use the current owner-authorized baseline and explicitly authorized changes as active authority. Archived revisions, old results, commit messages and signature verification are historical evidence, not new authorization. Record active baseline and superseded history in the relevant governing records. Advance any protected baseline only after explicit owner approval and independent verification; never merely to suppress a violation.

## Destructive operation rules

No force push, history rewrite, branch deletion, evidence erasure or destructive reset without explicit owner authorization and verified recovery plan. Do not discard unrelated worktree changes.
