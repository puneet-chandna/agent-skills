# Workers, integration, and cleanup

## Worker brief

Give each worker a fresh brief with just the applicable context. Use focused implementation slices and read-only reviewers. The coordinator owns public decisions and the shared checkpoint. A worker can recommend a larger change when evidence warrants it and return the decision to the coordinator.

```markdown
Task and audit IDs
Target path, starting revision or diff, scope, relevant evidence and project instructions
Role and files or resources owned, permitted changes and actions
Installed skill to read if applicable, and project-specific commands or fixtures
Acceptance check, expected output/state, and known baseline failures
Return status, what changed, exact commands and observed results, diff or artifact location,
blockers and residual files/services. Keep logs in scratch and link relevant excerpts.
```

Ask for the smallest complete result with evidence. If a worker is blocked, recover its useful work and change the input, scope, or environment before retrying. Run cleanly bounded read-only investigations in parallel with compatible implementation. Avoid duplicate work on a slice that is already in progress. Compare approaches only where a consequential tradeoff remains.

## Integration gate

- Compare the worker result with its assigned base and acceptance contract. Check changes across source, tests, configuration, generated output, and docs when relevant. Check the actual diff for overlap with user work and other slices. Serialize and resolve conflicts with the needed owners.
- Verify the result in the integration workspace. A worker test on an isolated branch establishes only its own state. When the combined change involves packaging, schema, configuration, or shared dependencies, run the downstream consumer against the final integrated state. Preserve the existing contract where the audit did not call for changes.
- Use a fresh review of higher-risk work, including migrations, data correctness, dependency or interface changes, and cleanup that removes existing code. For a small low-risk change, one review pass can cover both scope and correctness. Keep check names and evidence concise in the checkpoint.

## Cleanup during and after phases

- Register owned paths and processes when created, including worktrees, fixtures, patches, generated outputs, downloads, services, databases, containers, and logs. Dispose of an item when no live worker or future check depends on it and any required evidence or edits are retained.
- Diff against the recorded starting state. Remove only proven revival-owned scratch, and stop only processes or services the revival started. Use exact paths and identifiers. Existing ignored or untracked files, database volumes, and branches can contain user work. Preserve anything with unclear ownership and record what it is and why it remains.
- Before removing a temporary worktree or branch, confirm the accepted changes are present on the integration target or captured in an authorized, recoverable artifact. Inspect untracked and ignored contents for useful work, then use the host's supported archive or removal operation. Keep scratch work that is needed for resume and supply its location. Use targeted cleanup instead of blanket resets, broad cleans, or deleting dirty worktrees.
- Treat deletion of existing code, data, configs, or migrations as a scoped project change. Trace user-facing behavior and callers, review the diff, and rerun relevant checks. Use a separate reviewable slice for meaningful removals. Changes that can destroy data or affect external systems still require the applicable authorization.

See [OpenAI’s subagent guidance](https://learn.chatgpt.com/docs/agent-configuration/subagents) for focused worker roles and the [Git worktree manual](https://git-scm.com/docs/git-worktree) for linked worktree behavior.
