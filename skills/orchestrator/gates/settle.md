# Settle

## Entry Guard

The router selected this gate: a Track is `verified` with every Charter target deployed, or every Track is `settled` in an open run.

## Inputs

- the finished Track rows with their evidence
- the run's exit criteria

## Boundary

Settle owns closing finished Tracks and closing the run. It is the run's terminal guard.

## Bounded Action

1. **Close Tracks.** Mark each finished Track `settled`, then send it one `settled` line so it removes its worktree and every resource it started. Archive its thread when the host can.
2. **Close the run.** When every Track is `settled`, check each exit criterion against Ledger evidence. All hold: mark the run `closed` and send the final report. A criterion that fails with no Track covering it becomes a new `proposed` Track.

## Invariants

- A Track settles only with `verified` evidence for every target.
- The run closes only when every exit criterion holds.

## Completion Evidence

- `settled` Track rows and the `settled` lines sent
- per exit criterion: the evidence that holds it, or the new Track that covers it

## Declared Exits

- `complete` `track_settled`: finished Tracks are closed.
- `complete` `gap_tracked`: an unmet exit criterion has a new `proposed` Track.
- `complete` `run_closed`: every exit criterion holds; the final report is sent.

## Handoff and Re-entry

Write the Track rows, Run section, and one Events line per [the Ledger contract](../references/ledger.md), then re-enter [the router](router.md).
