# Audit handoff and checkpoints

## Intake

An audit can be a chat report, document, or plain text plan. Locate its target and revision, current consumer, what still works, finding IDs or stable labels, reported severity and evidence, original commands, actual and expected output, proposed steps, and unresolved assumptions. Keep links or file paths to source evidence. Assign short IDs if the audit has none. If the report and checkout disagree, verify the material differences and keep the evidence for the updated decision. A new issue that prevents an agreed acceptance check belongs in the plan. An unrelated problem belongs in the handoff unless the user expands scope.

For each item, distinguish observed defects, stability or infrastructure gaps, missing functionality, optional improvements, and verification-only claims. Link shared fixes back to all affected items. Preserve the original acceptance target when adjusting implementation or changing order. Material changes to user-visible intent, data handling or the authorized scope require direction when they cannot be resolved from the user and project evidence.

## One durable record

Use an existing project task record or user-approved handoff location if suitable. Otherwise choose a permitted location that a later session can reopen, such as host task storage, a writable sibling folder, or an already ignored workspace folder. Give its path at the first checkpoint. If only temporary storage is available for a long run, surface the limitation and provide an exportable checkpoint in the handoff. Keep the ledger, logs, and any local state outside the deliverable diff. Retain durable copies of evidence needed to resume and keep credentials and sensitive output out of the record.

For one sitting, a compact task list is enough. For longer work, keep one source of truth with these fields:

```markdown
# Project revival checkpoint
- Target, audit location and revision, active branch and integration workspace
- Baseline environment, pre-existing changes and failures, current integrated revision or diff reference
- Agreed scope and any external actions explicitly authorized
- Last completed phase, last passing consumer check, and next runnable action

## Work items
- ID and audit evidence → phase, dependencies, owner, acceptance command and expected result
- Status, resulting revision or patch, actual check result and evidence location
- Blocker, exclusion, or changed decision with reason, where applicable

## In-flight work and cleanup
- Worker/task, workspace and base, last known state, where to recover unintegrated edits
- Owned artifact or service, exact path or identifier, safe removal condition, disposition
```

Use **pending**, **in progress**, **integrated**, **verified**, **blocked**, or **excluded** as needed. Verified means the expected outcome was observed on the integration state. A superseded or already-resolved finding still gets a link to its replacement or fresh evidence. Keep one active coordinator per integration workspace. Only that coordinator updates the record. Save updates atomically where possible, at state changes and before a context reset or handoff. Save accepted edits as a recoverable patch, integration diff, or authorized commit. Check that untracked additions needed for the deliverable are included in a patch and that pre-existing user edits are excluded. If work is still running, record its state before moving on.

## Resume after an interruption

1. Locate the checkpoint, audit, integration workspace, and recorded worker outputs. Compare actual revision, staged and unstaged diffs, untracked files, and active worktrees with the record. Check for an active coordinator before taking over and for active workers or processes before retrying or cleaning up.
2. Inspect incomplete integrations and rerun the smallest relevant acceptance check on the current tree. Treat a verified entry as provisional if its tested change or environment cannot be found. Reapply a recoverable patch if safe or redispatch the missing work from the current base. Preserve changes you cannot attribute.
3. Bring the checkpoint up to date and take the next executable item. Re-run a broader phase gate if the base or a shared contract changed. Leave the most recent integrated state runnable where possible and identify any remaining dirty workspace needed for recovery.

For the rationale behind incremental handoffs and executable progress checks, see [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents).
