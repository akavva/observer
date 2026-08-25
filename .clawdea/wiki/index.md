# Observer wiki

This wiki documents the runtime behavior of the shell logic embedded in `observer.yaml` and `tekton-task.yaml` — the process-detection/cgroup-detection, tree-discovery, and sampling mechanics that CLAUDE.md summarizes at a high level. Two sibling implementations exist for two different deployment constraints: `observer.yaml` is a standalone Pod (`step-1`/`step-2`/`step-3` run sequentially via a shared semaphore file, `observer` tracks each in turn via `shareProcessNamespace` + `/proc`), and `tekton-task.yaml` is a real Tekton `Task` (steps sequenced natively by Tekton, `observer` sidecar tracks each via cgroup v2 accounting since Tekton doesn't expose `shareProcessNamespace`). Read the relevant page before editing the corresponding block of shell.

## Concepts

- [Target detection and lifecycle](concepts/target-detection-and-lifecycle.md) — `observer.yaml`: how the observer finds each step's target PID via its own marker string, the self-PID exclusion that keeps the observer from matching itself, and what governs when each step's sampling loop starts and stops.
- [Process tree discovery](concepts/process-tree-discovery.md) — `observer.yaml`: the per-sample `/proc` walk that reconstructs the current step's target's live descendant tree.
- [Resource sampling](concepts/resource-sampling.md) — `observer.yaml`: how tick/RSS readings become CPU-cores and peak-RAM numbers per step, how peaks reset between steps, and the reaped-child double-counting gotcha.
- [Tekton cgroup-based observer](concepts/tekton-cgroup-observer.md) — `tekton-task.yaml`: why `shareProcessNamespace` isn't available inside a real Tekton `Task`, the PID-namespace-relative dead ends that ruled out simpler ports, and the container-ID/cgroup-v2 mechanism that replaces marker detection entirely.
