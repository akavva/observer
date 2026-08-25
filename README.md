# Resource observer — sidecar for per-step CI resource sizing

Measures peak CPU/RAM per build step in a multi-container pod (no metrics-server or
cluster monitoring stack needed) and prints a suggested `resources.requests/limits`
per step. Built as a proof-of-concept for right-sizing Tekton CI/CD pipeline steps.

Two implementations, for two different testing stages:

| File(s) | What it is | Use it to... |
|---|---|---|
| `observer.yaml` | A standalone plain `Pod`, no Tekton required | Quickly see the mechanism work, on any cluster |
| `tekton-task.yaml` + `tekton-taskrun.yaml` | A real Tekton `Task` + `TaskRun` | Validate the pattern the way it'd actually run in a Tekton pipeline |

Full design details (why two implementations, what each mechanism does and why) are
in [CLAUDE.md](CLAUDE.md) and the wiki at [`.clawdea/wiki/index.md`](.clawdea/wiki/index.md).

## Prerequisites

- A Kubernetes cluster and `kubectl` pointed at it (a local `minikube` cluster is fine —
  everything below was validated end-to-end on one)
- For the Tekton path only: [Tekton Pipelines](https://tekton.dev/docs/pipelines/install/)
  installed on that cluster

## Step 1 — try the plain-Pod demo first

No Tekton needed. This validates the underlying mechanism (marker-based step detection,
`/proc` sampling) in isolation.

```bash
kubectl apply -f observer.yaml
kubectl get pod resource-observer-demo -w   # wait until observer shows READY 0/4 -> Completed... in progress
kubectl logs -f resource-observer-demo -c observer
```

You should see three `--- step-N: ... ---` sections stream by, each with `sample:` lines,
then a final table:

```
STEP       PEAK_CPU   PEAK_RAM    CPU_LIMIT    RAM_REQ    RAM_LIMIT
step-1        0.54         3Mi        0.65         3Mi           4Mi
step-2        1.23         3Mi        1.48         3Mi           4Mi
step-3        1.01         3Mi        1.21         3Mi           4Mi
```

Clean up:

```bash
kubectl delete -f observer.yaml
```

## Step 2 — try the real Tekton Task

This is the version meant to represent how you'd actually run this in a Tekton pipeline —
sequential `steps:` plus an `observer` sidecar, with no `shareProcessNamespace` dependency
(Tekton doesn't support that pod-level field, so this version reads cgroup v2 accounting
files directly instead — see the wiki page
[`tekton-cgroup-observer.md`](.clawdea/wiki/concepts/tekton-cgroup-observer.md) for why).

Install Tekton Pipelines if you haven't already:

```bash
kubectl apply -f https://storage.googleapis.com/tekton-releases/pipeline/latest/release.yaml
kubectl -n tekton-pipelines rollout status deployment/tekton-pipelines-controller --timeout=180s
kubectl -n tekton-pipelines rollout status deployment/tekton-pipelines-webhook --timeout=180s
```

Install the Task (this also creates the `ServiceAccount`/`Role`/`RoleBinding` the
observer sidecar needs to look up its own pod's container IDs):

```bash
kubectl apply -f tekton-task.yaml
```

Trigger a run (`generateName` means every `create` makes a fresh, uniquely-named run —
run this as many times as you want):

```bash
kubectl create -f tekton-taskrun.yaml
kubectl get taskrun -w   # wait for SUCCEEDED
```

Read the results — Tekton prefixes sidecar containers with `sidecar-`:

```bash
POD=$(kubectl get taskrun --sort-by=.metadata.creationTimestamp -o jsonpath='{.items[-1:].status.podName}')
kubectl logs "$POD" -c sidecar-observer
```

Same per-step table as the plain-Pod version, at the end of the log.

Clean up a single run:

```bash
kubectl delete taskrun -l tekton.dev/task=build-with-observer
```

Remove the Task + RBAC entirely:

```bash
kubectl delete -f tekton-task.yaml
```

## What to check when you look at the results

- Does the per-step `PEAK_CPU`/`PEAK_RAM` roughly match what you'd expect for that
  step's actual workload (lint should be cheap, build/test heavier)?
- Run it a handful of times — the script's own output already warns single-run numbers
  are noisy; look at spread across runs before trusting a number enough to act on it.
- The suggested `CPU_LIMIT`/`RAM_REQ`/`RAM_LIMIT` columns use a fixed formula
  (CPU peak×1.2 limit; RAM peak×1.1 request / peak×1.3 limit) — treat these as a
  starting point, not gospel.

## Next steps for real (non-demo) use

The Tekton version here uses synthetic `dd`/`md5sum` steps and hardcoded step names
(`step-1`/`step-2`/`step-3`). Wiring this into your actual production pipeline needs more
than swapping images — see the "Next steps" discussion in your conversation history with
Claude for the concrete list (merging the sidecar into your real `Task`, RBAC on your
real pipeline's `ServiceAccount`, genericizing the step-name matching, and a security
review of the `hostPath` mounts under your cluster's PodSecurity policy). Come back with
results from this local test and we can plan that next.
