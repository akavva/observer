# Target detection and lifecycle

**Purpose**: Locates each build step's PID via a per-step marker string and defines the observer's start/stop lifecycle relative to that one PID, once per step, in sequence.

## Invariants

- The observer identifies a step's target PID purely by grepping `ps -ef` for that step's literal marker string (`PROFILE_TARGET_MARKER_STEP_1` / `_STEP_2` / `_STEP_3`) — a case-sensitive substring match anywhere in the command line, not a lookup by container name or PID 1. See [observer.yaml](../../../observer.yaml) (each `step-N` container's `echo`, and the observer's `track_step()` function).
- Detection is parameterized: a `track_step(STEP_NAME, STEP_MARKER)` shell function runs once per step, called in order (`step-1`, then `step-2`, then `step-3`). Each call is a fresh detection-then-sample cycle scoped to that step's marker; nothing about the mechanism assumes a single global target.
- Because every marker string appears in the *observer's own* script text too (as literal arguments to the three `track_step` calls), the observer excludes its own PID explicitly — `awk -v self="$$" '$1 != self {print $1}'` — rather than relying on incidental substring exclusion. The single-marker version of this script got away with `grep -v grep` alone because "grep" happened to appear only in the transient grep subprocesses' own command lines; that coincidence stops protecting you the moment your own script contains another marker literal, which is exactly what happened here. See [observer.yaml](../../../observer.yaml) (`track_step`'s `ps -ef | grep ... | grep -v grep | awk -v self="$$" ...` line).
- Marker text is present in a step container's argv from the moment that container starts — the entire script passed to `sh -c` becomes that process's argv, regardless of which line is currently executing. `step-2` and `step-3` block at the top of their scripts on a semaphore file (`/shared/step1_done`, `/shared/step2_done`) before doing real work, but their marker is matchable by `ps -ef` immediately, even while still waiting. So `track_step` for a later step can find its PID and start sampling during that step's idle wait phase — harmless for peak tracking (idle ticks are near zero and don't move the max), but means "detected" is not synonymous with "doing real work yet".
- Detection polls every 0.2s for up to 150 iterations (~30s timeout) per step. If a step's marker never appears in that window, `track_step` records a `0`/`0` peak for that step and returns instead of blocking the remaining steps indefinitely. See [observer.yaml](../../../observer.yaml).
- A step's tracked PID is captured once per `track_step` call and never re-resolved within that call. If that process exits and a new marker-matching process later spawns *for the same step*, the observer will not notice — the sampling loop's exit condition is tied solely to the PID captured at the start of that step's `track_step` call.
- `shareProcessNamespace: true` on the Pod is required for the observer to see any step container's processes in `ps -ef` / `/proc` at all; without it every step's marker detection times out.

## Resolution pipeline

1. Pod starts all four containers together. `step-1` echoes its marker and starts working immediately; `step-2` and `step-3` echo their markers only after their semaphore-file wait unblocks, but their marker is present in argv (and thus `ps`-matchable) from container start regardless.
2. `observer` calls `track_step("step-1", "PROFILE_TARGET_MARKER_STEP_1")`: polls `ps -ef | grep <marker> | grep -v grep | awk -v self="$$" ...` every 0.2s (max 30s), takes the first non-self matching PID via `head -n1`.
3. On success, that `track_step` call enters its own per-second sampling loop, with fresh peak/baseline state — see [Process tree discovery](process-tree-discovery.md) and [Resource sampling](resource-sampling.md).
4. Loop condition is `[ -d /proc/$TARGET_PID ]`: purely the presence of that step's captured PID's proc directory. The loop exits the instant it disappears, regardless of whether descendants are still alive, and `track_step` returns that step's peak CPU/RAM to the caller.
5. The observer repeats steps 2–4 for `step-2` then `step-3`, in that fixed order — a later step's `track_step` call doesn't start until the previous step's loop has exited.
6. After all three steps finish, `observer` prints a per-step table with peak CPU/RAM and a provisional `resources.requests/limits` sizing suggestion per step (CPU ×1.2 for limit; RAM ×1.1 request / ×1.3 limit).

## Anti-patterns

- **Marker collision** — if a real workload (swapped in per CLAUDE.md's "replace each step's image/command" guidance) has multiple processes whose command line contains that step's marker substring (e.g. a wrapper script re-execing with the same args), `head -n1` picks an arbitrary one of them as the tracked target.
- **PID-gone-but-descendants-alive** — a step's loop can exit while forked descendants of that step's target are still running (target shell exits, background children remain), silently missing their tail-end resource usage since the exit condition checks only the original target PID, not the whole tree.
- **Assuming a new marker string is automatically self-exclusion-safe** — adding a fourth step (`PROFILE_TARGET_MARKER_STEP_4`) without checking that the self-PID exclusion (`self="$$"`) is still in place, and not just relying on the coincidental presence of "grep" in the script, reintroduces the self-match risk described above.

## Source pointers

- [observer.yaml](../../../observer.yaml) — single-file manifest; `step-1`/`step-2`/`step-3` containers each emit their own marker and gate on a shared `emptyDir` semaphore file, `observer` container's `track_step()` function (detection + outer loop condition) and its three sequential call sites.
