---
name: project-revival-audit
description: Use for assessment-only audits of dormant, inherited, or unfinished repositories when asked what still works, whether the output can be trusted, or what it would take to revive or finish the project.
---

# Project Revival Audit

Assess the project as it exists and stop after the assessment and recovery plan. Do not fix it, edit tracked files, commit, change dependency declarations or lockfiles, deploy, or write to real services. Follow the user's scope and applicable project instructions. Preserve existing user changes and use a disposable copy or scratch outputs for commands that may write files. Inspect setup and run scripts for live writes before execution. Use isolated fixtures, credentials, services, and caches where needed. Install declared prerequisites in the disposable environment when permitted.

## 1. Identify the target and run it

Confirm which checkout, revision, or release the audit covers. Record starting Git status including untracked files, if applicable. Inspect enough instructions, manifests, scripts, CI, and fixtures to identify the normal consumer, entry point, and expected output. Report purpose, stack, and recent substantive maintenance only where supported. If intent is ambiguous, state the provisional target and proceed with independent checks.

Run these checks before deep code reading, where applicable:

1. Try the documented setup and build on the available environment. Record the exact commands, runtime and relevant tool versions, and whether setup was reproducible from declared versions or a lockfile.
2. Run the normal test suite. Record scope, pass, fail and skip counts where available, elapsed time, and any tests that could not run. Determine whether the tests cross the real entry point and check user-visible outcomes.
3. Drive the primary consumer workflow with the smallest representative input. Run a shipped or release-built artifact through its real consumer entry point from outside the source tree when applicable. Identify each tested artifact's origin. For a source-only project or an absent release path, state what applies and test the source entry point. For a monorepo, cover the main consumer workflow and any materially different entry points in scope.
4. Use a fresh output location or disposable state and inspect the result. Compare output content or state against a credible expected result. Check whether a successful status, healthy log, or existing file could mask skipped work, stale output, partial results, or swallowed errors. Probe one consequential failure or boundary case where practical.

Use [verification guidance](references/verification.md) when a run is blocked, a release differs from the source path, or the result supports a data, benchmark, or research claim.

## 2. Trace behavior and continue past blockers

Trace the path from the public entry point through configuration, input, dependencies, processing, and output or persisted state. Reconcile the consumer-facing promise with execution, code, and history. Identify what works, what regressed, and what is supported by evidence as unfinished. Describe unknown intent as unknown.

Capture the first failure as observed. Try a supported alternative runtime, configuration override, or smaller reachable path if it can isolate the cause. Label each diagnostic change and its effect on coverage. Verify an independent component when the full workflow is blocked, then continue checking the remaining material paths. Never use a workaround's success as evidence that normal usage works. Distinguish a repository defect, a documented prerequisite, and a limitation of the audit environment.

Use targeted searches to validate plausible failure mechanisms. Follow settings through their actual readers and consumers, compare overlapping defaults and units, and trace stubs, ignored failures, and incomplete branches to reachability and consequences. Examine state, retries, concurrency, and reproducibility where they affect correctness. Check CI triggers and actual jobs, release contents, runtime compatibility, and materials needed for setup. Prioritize gaps that affect adoption or trust. Age, TODOs, and missing cross-file references alone are insufficient evidence.

## 3. Grade the evidence and consequence

- **VERIFIED** means executed and observed under the stated conditions. Include exact commands, relevant working directory, inputs and overrides, exit status, and a short verbatim excerpt. For silent failures, show how you checked for missing, stale, or partial output. Include the first causal error and relevant stack frames when present.
- **TRACED** means a reachable code or configuration path establishes the behavior under stated conditions. Cite the controlling path and explain what follows.
- **SUSPECTED** means material uncertainty remains. State the evidence, why it is insufficient, and the shortest check to resolve it.

Every significant finding needs expected behavior, actual behavior, impact on the consumer, and `path:line` references. Cite the expectation's source when it matters. Tie absent files or stages to the code or documentation that requires them. Mark an unproven root cause separately even when the symptom is verified. Quote only the lines needed to support each finding and redact secrets.

- **P0 · Unusable** — A normal path to the core outcome fails, silently produces nothing, or corrupts data.
- **P1 · Untrustworthy** — The path runs, but a consequential result is wrong, incomplete, misleading, or irreproducible under its stated contract.
- **P2 · Revival risk** — A material setup, compatibility, documentation, testing, CI, or robustness gap threatens adoption or continued use.
- **P3 · Minor** — Low-impact hygiene with a concrete consequence.

Order findings by consequence and group related symptoms under a shared cause when supported. A missing optional feature or blocked verification is insufficient for P0 on its own. A confirmed missing capability can be P0 if it prevents the core workflow. Project age alone does not require a revival step.

## 4. Deliver the assessment

Start with a 3–5 sentence **Verdict**. Choose **Working**, **Mostly working**, **Partially implemented**, **Broken**, or **Unclear** for the stated consumer and entry point. Say whether the outputs can be trusted, what kind of revival work is needed, and the main reason. Qualify the verdict if checkout, packaged, or component behavior differs.

Then report **What I verified** (target, environment, commands and outcomes), **What still works**, **P0 findings**, **P1 findings**, **P2 / P3 findings**, **Incomplete / missing work**, and **Not verified** (blocker and consequence for confidence). Keep thin sections brief. Put the command and evidence adjacent to each reproduced finding or cross-reference the exact reproduction under **What I verified**.

Finish with a **Revival plan** covering required work for usability, recommended follow-up, and optional cleanup. Sequence the smallest path to a trustworthy core outcome. Give each step a rough effort or range, a reviewable commit boundary, and a way to verify it. State assumptions that may change the estimates. End with the single most useful **Next action**. Before concluding, compare the original checkout with its starting state and disclose any audit-created changes or remaining artifacts.

For a handoff to `project-revival-execution`, identify the target revision, report scope, and any local changes or assumptions relevant to the evidence. Give findings short IDs and reference them from the proposed steps. Retain the baseline reproduction, expected result, and blockers so execution can recheck them. Supply the handoff in the report or in a user-requested location outside the target checkout.
