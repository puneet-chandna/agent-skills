---
name: project-revival-execution
description: Use when asked to implement, finish, or resume a project revival from an audit or recovery plan, including dormant or unfinished projects that need phased fixes, verification, cleanup, and a durable handoff.
---

# Project Revival Execution

Carry an authorized revival through implementation and verification. The main chat coordinates scope, dependencies, worker assignments, integration, decisions, and checkpoints. Delegate investigation, implementation, tests, review, and cleanup to bounded subagents when available. Use one serial worker for a small or tightly coupled project. For larger projects, run independent work in parallel. If subagents are unavailable or prohibited, keep the same boundaries and execute serially.

## 1. Confirm the handoff and current baseline

Use the supplied audit, plan, or checkpoint, including reports from `project-revival-audit`. A report in chat is enough. If no usable audit exists, have a worker establish a read-only baseline using that skill when installed. Read the [checkpoint guidance](references/checkpoints.md) for the audit intake, interrupted work, or a run likely to span sessions.

Confirm the target repository, audited and current revisions, branch, local changes, supported environment, and user-authorized work. Recheck the main reproducer and material stale findings before editing. If resuming, first reconcile the checkpoint with actual diffs, worker outputs, and acceptance results. Keep a record of pre-existing user changes and failures. Preserve them through integration and cleanup.

Map every audit finding and plan step to a work item, with dependencies, ownership, expected change, and an observable acceptance check. For a full revival, cover all actionable items in the plan, with optional work last. Honor narrower requests and explicitly record exclusions, blocked items, and findings disproved by new evidence. Treat suspected defects as verification tasks until established. Group items that share one fix and apply the smallest change that meets the contract.

## 2. Work in phases

Use these phases in dependency order. Combine them for small projects while retaining their checks. Split them into independently verifiable slices for large projects.

1. **Baseline and setup.** Establish repeatable setup, the failing consumer path, and a workable test environment. Record sandbox limitations and unavailable dependencies separately from project defects.
2. **Restore use.** Remove blockers to building, installing, starting, and reaching a meaningful result through the normal consumer path. Exercise the built or shipped artifact where applicable.
3. **Restore trust and finish scope.** Fix incorrect, stale, or partial results, then complete the in-scope missing workflows in dependency order. Verify actual output and relevant failure behavior. Include security or data integrity blockers as early as their consequences warrant.
4. **Harden and clean up.** Land in-scope CI, compatibility, documentation, and optional improvements. Remove disposable revival artifacts throughout the run and close out remaining ones after verifying the integrated result. See [worker and cleanup guidance](references/workers.md).

At a phase boundary, run checks against the combined integration state. Reuse the audit reproducer, run affected tests and applicable build or packaging checks, and inspect actual consumer output. Record any failure that persists, distinguish baseline failures from regressions, and continue unaffected work. Confirm prerequisites before dispatching dependent work. Keep unfinished slices out of the verified checkpoint.

## 3. Delegate, review, and integrate

Give each worker the relevant audit evidence, target revision and workspace, exact ownership, effective permissions, acceptance checks, and expected return format. Use [the worker brief](references/workers.md) when dispatching. Select installed skills by the actual task, such as debugging, database migrations, UI, accessibility, testing, or review. Provide the name or path and tell the worker to read the skill. Apply applicable project and host instructions. Skills and delegation do not expand authorization.

Parallelize only independent work with isolated writable state, including databases, ports, and build outputs. Serialize tasks that share files, schema, manifests, contracts, or generators when their effects can conflict. Reuse a suitable checkout for serial work. Use supported worktree tools or disposable isolated copies when there are concurrent writers. When isolation is unavailable, serialize writes.

Have workers return compact results and evidence locations. Inspect each patch and independently check acceptance on the integrated state. Use a separate read-only reviewer for risky or cross-cutting slices when available. The coordinator owns integration into the target, any authorized commit boundaries, and checkpoint updates. Keep unrelated diff out of the result. Follow actual authorization for commits, pushes, merges, releases, or live data changes.

## 4. Persist and close

For multi-session work, maintain one durable, compact checkpoint outside the deliverable diff. Update it after accepted slices, material decisions, blockers, and before a pause or handoff. Write the next runnable action and record where unfinished changes live. Use the host's continuation facilities when authorized and available. An inactive session can resume from the checkpoint when invoked again.

Continue through the agreed scope, including recoverable failures and independent work around blockers. Ask only for decisions or access that materially block progress. Give brief updates at meaningful changes. Before closing, reconcile every in-scope item with current evidence, run the final consumer path against the combined result, and check the deliverable diff and cleanup inventory. Report completed work, exact validation, remaining blockers or exclusions, and the location of retained work or the resume checkpoint. Call the revival complete only when every in-scope deliverable is verified or its disposition is explicitly agreed. A blocked or unverified deliverable remains open.
