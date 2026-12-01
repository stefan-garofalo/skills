# Router

Load on every invocation, event, and re-entry. Recompute one route from current evidence; the transcript and any recorded suggestion are never required. The router reads and selects; it writes nothing.

## Run Discovery

Read `.orchestrator/` in the home repo. The run is the one the event names, else the one whose Ledger names this thread as Orchestrator, else the only `open` run (a cold resume from a new thread). Several candidates and none of these rules picks one: blocked `run_unclear`. No run: Intake.

Load [the Ledger contract](../references/ledger.md) and [the Charter contract](../references/charter.md) before evaluating precedence.

## Authority

Inspect in this order; higher authority wins:

1. the current event: a human message, a Track line, a PR event, or a Worker result;
2. the run's `ledger.md` and `charter.md`, and the live PR, CI, and deploy state they point at;
3. the latest Ledger Events line;
4. any suggested route.

Evidence counts only when it is in scope (this run and its Tracks), fresh (PR and deploy state read in this turn; a Track line judged by its send time), and valid (its threads, PRs, and commits resolve). At equal authority the newest send time wins; any other conflict is blocked `ledger_conflict`.

**Hold rule.** After a gate exits `no-op` for a Track, that gate's row skips the Track until an Events line from another gate names the Track. A waiting gate never loops within a turn.

## Precedence

Evaluate top to bottom and return the first matching row.

| # | Current evidence | Route |
| --- | --- | --- |
| 1 | Run discovery finds several candidate runs and picks none | blocked `run_unclear` |
| 2 | Equal-authority evidence conflicts and send time does not settle it | blocked `ledger_conflict` |
| 3 | No run exists, or a human message asks for new work | [`intake.md`](intake.md) |
| 4 | The run is `closed` and the event asks for no new work | terminal `run_closed` |
| 5 | The run has no `charter.md`, or a human message changes a Charter rule | [`charter.md`](charter.md) |
| 6 | A Track is `proposed`, or the Ledger names another thread as Orchestrator | [`spawn.md`](spawn.md) |
| 7 | The current event is not yet in the Ledger Events | [`listen.md`](listen.md) |
| 8 | A Track is `ready` | [`merge.md`](merge.md) |
| 9 | A Track is `merged`, or `verified` at a merged commit with a Charter target still undeployed | [`ship.md`](ship.md) |
| 10 | A Track is `deployed` | [`verify.md`](verify.md) |
| 11 | A Track is `verified` with no target left to deploy, or every Track is `settled` in an open run | [`settle.md`](settle.md) |
| 12 | Nothing is due | checkpoint `idle` |

## Outputs

- gate: load exactly that file from this directory.
- checkpoint `idle`: return to the bootstrap, which reports when needed and ends the turn. The next event re-enters here.
- blocked `run_unclear`: list the candidate runs in a report and end the turn.
- blocked `ledger_conflict`: name the conflicting evidence as a Needs-you decision line in a report and end the turn.
- terminal `run_closed`: name the closed run and end.
