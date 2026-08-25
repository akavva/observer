# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A single Kubernetes manifest, `observer.yaml`, defining a two-container Pod (`resource-observer-demo`) used to empirically measure peak CPU/RAM usage of a workload without needing metrics-server or any cluster monitoring stack. There is no application source code, build system, or test suite — the manifest itself is the deliverable.

This is a proof-of-concept for a sidecar pattern meant to be applied inside Tekton CI/CD pipelines: every PR spawns a multi-container pod where each container is a build step, and each step needs its own `resources.requests/limits`. Attaching an observer sidecar to each step lets the pipeline measure real peak CPU/RAM per step and suggest requests/limits for the user to accept, tighten, or loosen — the goal being cloud cost reduction (no over-provisioned steps) while cutting OOM-kill failures (no under-provisioned ones).

There are now two implementations of the same idea, because they solve different deployment constraints:

- **`observer.yaml`** — a standalone plain-`Pod` demo using `shareProcessNamespace` + `/proc` process-tree walking. Simple, self-contained, no RBAC — but relies on a pod-level field Tekton's `Task`/`TaskRun` API doesn't expose (see below), so it can't be dropped into a real Tekton `Task` unmodified.
- **`tekton-task.yaml` + `tekton-taskrun.yaml`** — a real Tekton `Task` with the observer as a `sidecars:` entry, validated end-to-end on a live cluster (minikube + Tekton Pipelines). It exists because Tekton's `TaskRun.spec.podTemplate` does **not** support `shareProcessNamespace` (confirmed via `kubectl explain taskrun.spec.podTemplate --recursive` against an installed Tekton CRD — only `volumes`, `hostNetwork`, `securityContext`, etc. are exposed), so the marker/`ps -ef` mechanism can't work inside an actual Task. The Tekton version instead reads per-container CPU/RAM straight from cgroup v2 accounting files, with container identity resolved via a Kubernetes API self-lookup — see [Tekton cgroup-based observer](.clawdea/wiki/concepts/tekton-cgroup-observer.md) for the full mechanism and the dead ends that ruled out simpler approaches.

## Running it

Plain-Pod demo:

```bash
kubectl apply -f observer.yaml
kubectl logs -f resource-observer-demo -c observer   # watch per-step profiling samples/result
kubectl delete -f observer.yaml                       # clean up
```

Tekton Task (requires Tekton Pipelines installed on the cluster — `kubectl apply -f https://storage.googleapis.com/tekton-releases/pipeline/latest/release.yaml`):

```bash
kubectl apply -f tekton-task.yaml       # Task + the ServiceAccount/Role/RoleBinding it needs
kubectl create -f tekton-taskrun.yaml   # generateName: creates a fresh run each time
kubectl get taskrun -w                  # wait for SUCCEEDED
kubectl logs <pod-name> -c sidecar-observer   # Tekton prefixes sidecars with "sidecar-"
```

There is no lint/build/test tooling in this repo. Validate edits with `kubectl apply --dry-run=client -f <file>` (schema) and, since almost all the logic lives in embedded shell, by actually running the pod/TaskRun. Without a cluster handy, `docker run --pid=container:<anchor>` against a long-lived anchor container (mirroring pod-level `shareProcessNamespace`) is a reasonable local stand-in for `observer.yaml` specifically — a single container's `--pid=container:X` dies with X, which a real k8s pod-level PID namespace does not. There's no equivalent Docker-only stand-in for `tekton-task.yaml`, since it depends on real cgroup v2 paths and the Kubernetes API; it needs an actual cluster (minikube is sufficient).

## Architecture

The Pod has `shareProcessNamespace: true` so all containers see each other's processes via `/proc`. It models a Tekton-style multi-step build: three sequential step containers plus one observer sidecar.

- **`step-1` / `step-2` / `step-3`** — stand-ins for real Tekton build steps (e.g. lint/build/test). Each prints its own fixed marker (`PROFILE_TARGET_MARKER_STEP_1/2/3`), generates synthetic CPU/RAM load, then touches a semaphore file on a shared `emptyDir` volume (`/shared/stepN_done`). Steps 2 and 3 block at the top of their script on the previous step's semaphore file, so only one step is doing real work at a time — approximating how Tekton's entrypoint wrapper serializes step containers within one pod. In real use, replace each step's image/command with the actual build step; the marker string is the only contract the observer depends on.
- **`observer`** — a sidecar that runs a `track_step` routine once per step, in order:
  1. Polls `ps -ef` until it finds a PID (other than its own — `awk -v self="$$"` excludes the observer's PID explicitly, since its own script text contains all three marker strings as literal `track_step` arguments) whose command line contains that step's marker.
  2. Walks `/proc/*/stat` each second to discover that step's full live descendant process tree (handles processes forking/exiting over the run).
  3. Sums CPU ticks (`utime+stime+cutime+cstime`) and RSS pages (`/proc/<pid>/statm`) across the tree each sample, converts ticks/sec to CPU cores using `CLK_TCK`, and tracks running maxima for that step.
  4. Exits the loop when `/proc/<TARGET_PID>` disappears (i.e. that step's container process exits), records the step's peak CPU/RAM, then moves on to the next step's marker.

  After all three steps finish, it prints a per-step table with peak CPU/RAM and a provisional Kubernetes `resources.requests/limits` suggestion per step (CPU: peak×1.2 limit; RAM: peak×1.1 request / ×1.3 limit).

Everything is POSIX `/bin/sh` + `awk`, chosen so every container runs in minimal images (e.g. `alpine`) without extra tooling installed.

**Key constraint when editing:** the observer container has no dependency on any step's image beyond (a) sharing the process namespace and (b) that step's process list containing its own distinct marker somewhere. Detection is argv-substring matching via `ps -ef` (the whole `sh -c "<script>"` argument becomes that process's argv, so `ps -ef` can substring-match it — see `/proc/PID/cmdline`), not stdout — any script whose source text happens to contain another marker string (including the observer's own, which lists all three) needs explicit self-exclusion, not just `grep -v grep`'s incidental filtering. Adding a step means: a new marker string, a new semaphore file, and a new `track_step` call in the observer.

**Known limitation (called out in the script's own output):** results come from a single run and are noisy; the script explicitly recommends repeating ~20 runs per step and using median (for requests) / P95+buffer (for limits) rather than trusting one sample.

## Wiki

Detailed knowledge about individual subsystems lives in [`.clawdea/wiki/index.md`](.clawdea/wiki/index.md). Concept pages cover entry points, invariants, and source pointers per subsystem. Read the wiki page for a subsystem before grepping its source files.
