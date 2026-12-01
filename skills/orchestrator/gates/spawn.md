# Spawn

## Entry Guard

The router selected this gate: a Track is `proposed`, or this thread takes over a run whose Ledger names another Orchestrator.

## Inputs

- the `proposed` Track rows, with their start mode (`fork`, `adopt <thread>`, or `new`)
- the Charter: repos, base branches, model settings, host binding
- [the Track brief](../references/track-brief.md) and [the host binding](../references/hosts.md)

## Boundary

Spawn owns starting each Track and proving it started. A Worker runs the start check; Spawn keeps the Ledger write.

## Bounded Action

1. **Take over.** When the Ledger names another Orchestrator, write this thread's address into the Run section, then send each live Track one line with the new address.
2. **Brief.** Fill the Track brief for each `proposed` Track. Everything the Track needs is in the brief or in `charter.md`, never only in this thread's context.
3. **Start.** Mark the Track `launched`, then start it:
   - `fork`: fork this thread and send the brief as its first message. Without fork, spawn a new thread with the brief and the handoff.
   - `adopt <thread>`: send the brief to that thread.
   - `new`: spawn a thread in its repo on its base branch, with the brief and the Charter's model settings.
4. **Start check.** Start a Worker that, after about 2 minutes, reports whether the Track sent `started` (the Ledger shows it) or shows an active run. Without async Workers, the next wake runs the same check. Thread and worktree creation can fail with no signal to the sender; this check catches it.
5. **Record.** Write the thread address on the Track row.

## Invariants

- A Track is `launched` in the Ledger before its thread exists, so a repeated route never starts it twice.
- One start check per launch.

## Completion Evidence

- the thread address and brief for each launched Track
- a running start-check Worker, or a recorded check for the next wake, per launch

## Declared Exits

- `complete` `launched`: each `proposed` Track is launched and its start check runs.
- `complete` `taken_over`: this thread is the Orchestrator and live Tracks have its address.
- `blocked` `spawn_failed`: the host refused the spawn. The Track is `blocked` with the error and a Needs-you access item.

## Handoff and Re-entry

Write the Track rows and one Events line per [the Ledger contract](../references/ledger.md), then re-enter [the router](router.md).
