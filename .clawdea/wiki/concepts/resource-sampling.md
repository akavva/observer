# Resource sampling

**Purpose**: Converts per-second `/proc` readings for the current step's process tree into CPU core-usage and RSS measurements, tracks running peaks per step, and rolls all steps' peaks into one final sizing table.

## Invariants

- CPU cores for a sample come from the *delta* of cumulative ticks (`utime+stime+cutime+cstime`, summed across the tree from [Process tree discovery](process-tree-discovery.md)) between consecutive samples, divided by elapsed wall time and `CLK_TCK` — never from a single point-in-time reading. The very first sample after a step's target is detected is discarded (`FIRST=1` skip) because there is no prior tick baseline to diff against. See [observer.yaml](../../../observer.yaml).
- `CLK_TCK` and `PAGE_KB` are read once via `getconf` at observer startup (outside `track_step()`), with hardcoded fallbacks (100 Hz, 4 KB) if `getconf` fails or is unavailable — shared across all three steps, not re-read per step or per sample. An `alpine` image lacking `getconf` silently falls back to these defaults rather than erroring.
- Peak tracking state (`MAX_RSS_KB`, `MAX_CPU_CORES`, `PREV_TICKS`, `PREV_TS`, `FIRST`) is reinitialized at the top of every `track_step()` call — a step's peaks never carry over from the previous step. `step-2`'s peak CPU/RAM is computed purely from samples taken while `step-2`'s `track_step` call is active, with no memory of `step-1`'s numbers.
- Peak RSS (`MAX_RSS_KB`) is a simple running max over each sample's summed RSS pages × `PAGE_KB`, updated immediately (no baseline needed, unlike CPU). Peak CPU (`MAX_CPU_CORES`) is a running max over per-sample `CPU_CORES`, computed with `awk`'s `%.2f` formatting.
- `DT` (seconds between samples) is floored to a minimum of 1 to avoid a divide-by-zero or inflated rate if two timestamps land in the same second.
- When a tracked descendant exits and is reaped by its parent, its lifetime ticks get folded into the parent's `cutime`/`cstime` on the next read. If that descendant was already counted individually while alive, its work can register a second time in a later sample's tick delta — inflating `MAX_CPU_CORES` above that step's true peak core usage. This is a known source of the noise the script's final output explicitly warns about, and it's per-step: a burst of forked/reaped children during `step-2` only pollutes `step-2`'s numbers, not the other steps'.
- `track_step()` returns each step's peaks via two variables it sets as a side effect (`STEP_PEAK_CPU`, `STEP_PEAK_MB`) rather than a return value, since POSIX shell functions can't return non-integer data. The caller appends `"<step-name> <peak-cpu> <peak-mb>"` to a `RESULT_LINES` accumulator string after each call — this is plain string concatenation across three sequential calls, not an array, since POSIX `/bin/sh` has none.

## Resolution pipeline

1. Each iteration (inside whichever step's `track_step()` call is currently active), sum ticks and RSS pages across the current sample's `SET` (from process-tree discovery).
2. Update `MAX_RSS_KB` immediately against the new sum.
3. For CPU: on the first sample, store the baseline and skip printing (no prior delta exists); on subsequent samples, compute `(ticks_now - ticks_prev) / (CLK_TCK * elapsed_seconds)`, compare against `MAX_CPU_CORES`.
4. Store current ticks/timestamp as the baseline for next iteration's delta.
5. Loop exit is owned by [Target detection and lifecycle](target-detection-and-lifecycle.md) (`/proc/$TARGET_PID` presence); on exit, `track_step()` sets `STEP_PEAK_CPU`/`STEP_PEAK_MB` and returns to the caller, which appends a line to `RESULT_LINES` and moves on to the next step.
6. After all three `track_step()` calls finish, the observer pipes the accumulated `RESULT_LINES` through a `while read -r NAME CPU MB` loop, computing each step's CPU limit (×1.2) and RAM request/limit (×1.1 / ×1.3) with `awk`, and prints one row per step in the final table.

## Anti-patterns

- **Treating the missing first-sample CPU line as a bug** — it's expected per step; there is no tick baseline yet right after that step's target is detected.
- **CPU spikes from reaped children** — a short-lived descendant's ticks can be counted once while it's alive and again when its parent's `cutime`/`cstime` jumps after reaping it, inflating that step's reported peak. Don't treat a single anomalously high sample as ground truth without cross-checking against RSS/tree_size in the same log line.
- **Assuming peaks blend across steps** — they don't; each step's `MAX_CPU_CORES`/`MAX_RSS_KB` starts from zero at the top of its `track_step()` call, so a very expensive `step-1` has zero influence on `step-2`'s reported peak, even though they share the same shell process and `CLK_TCK`/`PAGE_KB` values.

## Source pointers

- [observer.yaml](../../../observer.yaml) — the `observer` container's `track_step()` function, sampling block from `SUM_TICKS=0` through the `sleep 1` at the end of the per-second loop, plus the three sequential call sites and the final `RESULT_LINES` table-printing block.
