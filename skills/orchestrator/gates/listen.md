# Listen

## Entry Guard

The router selected this gate: the current event (a Track line, a PR event, a Worker result, or a human message) is not yet in the Ledger Events. Listen is the steady state of the run.

## Inputs

- the event, with its send time
- the Charter and Ledger
- the live state of any PR the event names

## Boundary

Listen turns one event into Ledger state and at most one message out. It merges, deploys, and verifies nothing; the router selects those gates from the new state.

## Bounded Action

1. **Freshness.** Judge the event by its send time. A Track line sent before the Track's recorded last line is stale. Before acting on a line about a PR, read that PR's current state; an event the current state has overtaken is stale. An event from a thread or PR outside this run is out of scope. Log stale and out-of-scope events and change nothing else.
2. **Apply by event kind.**
   - **Track line.**
     - `started`: `working`.
     - `ready <PR> @ <commit>`: record the PR and commit; `ready`. A commit that is not on the PR is invalid: send it back to the Track.
     - `blocked <need>`: `blocked`. Work another Track owns goes to that Track as one line; access only the human has becomes a Needs-you access item.
     - `needs a decision`: decide it yourself when it is inside the Charter and easy to undo, log it, and send the answer. Otherwise open a Needs-you decision item.
     - `done`: the scope finished with nothing to merge; `verified` with that line as evidence and no deploy target.
   - **Start check result.** Started: no change. Silent: read the thread's error when the host can. First silence: back to `proposed` for a new launch. Second silence, or an error that names access: `blocked` with a Needs-you access item.
   - **PR event.** Record checks and review results. A head that moved after `ready` returns the Track to `working`.
   - **Deploy Worker result.** Live at the merged commit: `deployed <target>`. Failed: send the failure to the owning Track as a defect; `working`.
   - **Verification Worker result.** Pass: `verified <target>` with method, version, and result. Fail: send the defect with its evidence to the owning Track; `working`.
   - **Human message.** Match it to a Needs-you item by its id or quoted line. Log the answer in Decisions with the human's words, close the item, and return a `gated` Track to the status its item names. A scope change updates the exit criteria; a hold parks its Track; a release returns it to its earlier status. A status request or resume matches no item: log it; the bootstrap reports.
3. **Liveness.** When the host can read thread state, read each live Track before a report, and any Track silent past its expected next line. Give one verdict each:
   - `running`: the read shows an active run.
   - `waiting on <what>`: the turn ended and every remaining step waits on someone else.
   - `stalled`: the turn ended with a step the Track can take now. Send it that step, mark it `stalled` until its run starts, and log the restart.

## Invariants

- One event per Listen; the Ledger changes before any message goes out.
- A human gate opens only on approval as the skill root defines it.
- Every `running` claim in a report comes from a read in the same turn.

## Completion Evidence

- an Events line for the event, with its send time
- the changed Track, Needs-you, or Decisions entries
- before a report, with thread reads available: one liveness verdict per live Track, and the restart of each `stalled` one

## Declared Exits

- `complete` `event_recorded`: the Ledger holds the event and its effect.
- `no-op` `stale_event`: current state has overtaken the event.

## Handoff and Re-entry

Write the changed entries and one Events line per [the Ledger contract](../references/ledger.md), then re-enter [the router](router.md).
