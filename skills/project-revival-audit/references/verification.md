# Verification guidance

## When setup or the end-to-end path is blocked

- Preserve the original invocation and outcome. Identify the earliest causal error, including which interpreter, binary, service, package registry, or input was actually used. When practical, repeat the smallest failing command once or corroborate it with a focused check. Record intermittent or one-off results as observed.
- Compare declared, tested, and available environments. Look at runtime pins, manifest engine ranges, CI matrices, container bases, lockfiles, and actual installed versions. Verify time-sensitive compatibility claims against upstream release or support documentation. A failure on an unsupported host establishes the host limitation. A failure under the documented setup is stronger evidence of a project defect.
- Keep known working setups distinct from fresh installs. Use the locked install command when provided. Record whether a cache, unavailable registry, missing input, missing credential, or resolved unpinned version changes what the result demonstrates. Avoid copying host secrets or relying on generated or ignored files without checking whether consumers receive them.
- Use project fixtures first. If a fixture is missing, use minimal representative synthetic input and state what it cannot exercise. Where relevant, try a local fake service or a supported dry run to reach more of the path. An alternate runtime, fake service, or internal function proves only the behavior it exercised. If the target requires real data or infrastructure that is unavailable, report the limitation and the cheapest next verification.
- In an unfinished project, distinguish a documented working slice, a placeholder behind the public entry point, and a proposal with no supported implementation. Trace routing, feature flags, build profiles, and extension points before declaring code unused or a feature absent. Avoid inferring a previous working release from age or initial commits alone.

## Match the check to the consumer

- **CLI or library.** Use the public command or a fresh consumer process. If an installed artifact exists, run outside the checkout without source-path overrides or an editable install. Inspect the archive or bundle when the installed run differs. Test a representative call or input that reaches the claimed output, alongside an invalid or missing input where relevant.
- **App or service.** Perform a real user action in an isolated environment. Assert the response body or visible result and, where relevant, read the persisted state back through the normal path. A process listening or responding to a health check establishes startup only. Use a fresh request or clean storage to distinguish new results from old state.
- **Pipeline or research artifact.** Identify data and artifact versions, effective parameters, environment, and seeds where relevant. Check schema, units, counts, and representative values against a hand-computed fixture, known invariant, or independently established expectation. Compare with published outputs only when inputs and run conditions match closely enough. If determinism is claimed or necessary, rerun in fresh scratch state and compare semantic results with a justified tolerance. A toy fixture does not reproduce a scientific conclusion, and agreement on the same inputs does not establish external validity.
- **Notebook, plugin, or skills collection.** Exercise the intended notebook order or host integration. For a notebook, start from a fresh kernel where practical and distinguish saved outputs from new runs. For a plugin or skill, check the installed payload, discovery, invocation, and a representative task separately. Metadata validation establishes package shape. Behavioral claims require observing the intended host using it.

## Recognize misleading success

Before the run, write down the required side effect or output and how you will recognize it. Use a new output path and verify that it was created by this run and contains the expected result. If stale reuse is plausible, repeat with a known prior output in scratch state and check whether it is replaced, preserved, or mistaken for new output. An empty result can be valid for some inputs, so use a fixture that should produce a nonempty result. For services or data stores, use a known key or snapshot and check the resulting state. Inspect standard error, warnings, and downstream status alongside exit codes. If a command writes before failing, describe which effects persisted and how retrying would behave if that is material.

For an API that returns `202 Accepted` when a job is queued, the `202` establishes admission only. Follow the returned job ID to its terminal state and inspect the promised result. Cite the worker path if the job disappears or claims success before committing its changes.

## Method references

- The Institute for Research Software describes evaluating the product through a reproducible user tutorial alongside its maintainability. [Software Evaluation Guide](https://www.software.ac.uk/guide/software-evaluation-guide)
- PyPA documents how imports from the working directory and editable installs can conceal missing distribution files. [Source layout and flat layout](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/)
- The Turing Way discusses the data, code, environment, and methods needed to rerun an analysis. [Guide for Reproducible Research](https://book.the-turing-way.org/reproducible-research/reproducible-research/)
- OpenAI describes evaluating a skill through observable outcomes on representative tasks. [Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills)
