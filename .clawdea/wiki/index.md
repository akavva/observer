# Observer wiki

This wiki documents the runtime behavior of the shell logic embedded in `observer.yaml` — the process-detection, tree-discovery, and sampling mechanics that CLAUDE.md summarizes at a high level. The pod models a Tekton-style multi-step build (`step-1`/`step-2`/`step-3` run sequentially via a shared semaphore file, `observer` tracks each in turn). Read the relevant page before editing the corresponding block of shell.

## Concepts

- [Target detection and lifecycle](concepts/target-detection-and-lifecycle.md) — how the observer finds each step's target PID via its own marker string, the self-PID exclusion that keeps the observer from matching itself, and what governs when each step's sampling loop starts and stops.
- [Process tree discovery](concepts/process-tree-discovery.md) — the per-sample `/proc` walk that reconstructs the current step's target's live descendant tree.
- [Resource sampling](concepts/resource-sampling.md) — how tick/RSS readings become CPU-cores and peak-RAM numbers per step, how peaks reset between steps, and the reaped-child double-counting gotcha.
