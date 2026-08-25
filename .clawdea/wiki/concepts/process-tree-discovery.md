# Process tree discovery

**Purpose**: Discovers the current step's target PID's full live descendant tree from scratch on every sampling tick, by closing over parent-child edges read from `/proc/*/stat`.

## Invariants

- This walk lives inside `track_step()` and runs once per second for whichever step is currently being tracked (see [Target detection and lifecycle](target-detection-and-lifecycle.md)). It is entirely unaware of other steps — `SET` always starts from the single `TARGET_PID` that `track_step`'s caller passed in for *this* step, never from a previous step's tree.
- The descendant walk is a fixed-point closure over PPID edges, bounded at 15 rounds. A fork chain that grows deeper than 15 levels within a single one-second sampling tick is silently truncated — deeper descendants are missing from that sample. See [observer.yaml](../../../observer.yaml) (`ROUND -lt 15` loop).
- `SET` starts containing only the target PID; a process enters `SET` only when its PPID is already a member. A process reparented away from the tracked tree (e.g. to PID 1 after its parent exits) drops out and is no longer counted, even if it is a "real" descendant lineage-wise.
- PPID is parsed from `/proc/<pid>/stat` by splitting on `)` first (to skip past the process-name field, which can itself contain spaces or parentheses) and then taking the second space-separated token of the remainder — a fixed-column split on spaces alone would misparse names like `(my proc)`.
- A process that exits between the `/proc/[0-9]*` enumeration and the later `/proc/$p/stat` read is skipped via `[ -f ... ] || continue` / `cat ... || continue` guards; this is treated as "not part of the tree this sample," not an error.
- The walk re-executes from scratch every sampling iteration (once per second) — it carries no memory of the previous iteration's tree. Each sample is an independent, fresh closure over current `/proc` state.

## Resolution pipeline

1. Enumerate all PIDs on the system from `/proc/[0-9]*`.
2. Initialize `SET` to `" $TARGET_PID "`.
3. Repeat up to 15 rounds: for each PID not yet in `SET`, read its PPID from `/proc/<pid>/stat`; if that PPID is in `SET`, add the PID to `SET`. Stop early if a round adds nothing (`CHANGED=0`).
4. The resulting `SET` is this sample's process tree, consumed immediately by [Resource sampling](resource-sampling.md)'s summation step — no caching across samples.

## Anti-patterns

- **Assuming stable tree membership across samples** — because `SET` is fully recomputed every second, a process that forks and exits faster than the 1s sampling interval is invisible to peak tracking entirely.
- **Deep fork chains** — workloads that fork more than ~15 levels deep within one second will have their deepest descendants excluded from that sample's `SET`, undercounting CPU/RSS for that tick.

## Source pointers

- [observer.yaml](../../../observer.yaml) — the `observer` container's `track_step()` function, descendant-walk block (`SET=" $TARGET_PID "` through the `ROUND` loop).
