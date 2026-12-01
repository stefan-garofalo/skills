# Ledger Contract

`.orchestrator/<run>/ledger.md` is the run's durable state and the only handoff between turns. The router reads it on every turn; every gate exit writes it. Write it before the action it records.

## Run

- Run: `<slug>-<yyyy-mm-dd>`
- Orchestrator: this thread's address
- Home repo: path
- State: `open` | `closed`

## Exit Criteria

A checklist of what must be true to close the run. Update it when the human changes scope; it is the run's only goal.

## Tracks

| Track | Thread | Repo | Scope | Depends on | Branch | PR | Ready commit | Status | Last line (send time) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

Main path: `proposed` → `launched` → `working` → `ready` → `merged` → `deploying <target>` → `deployed <target>` → `verifying <target>` → `verified <target>` → `settled`. With several targets, `verified <target>` returns to Ship for the next one.

Side states: `gated (Nn)` (a Needs-you item holds it), `stalled` (no start, or an ended turn with a step it can take), `blocked` (waits on another Track or on access), `parked` (human hold).

A `proposed` row also records its start mode (`fork`, `adopt <thread>`, or `new`) and, for `fork`, a short handoff: done, next, open questions.

## Needs You

| Id | Kind | Line | Track | Return status | Opened |
| --- | --- | --- | --- | --- | --- |

- Id: `N1`, `N2`, …; never reused.
- Kind: `gate` | `access` | `decision`.
- Line: one quotable sentence that names the item and the reply expected: `Merge web-app PR #42 (new user-facing banner). Reply "go N1".`
- Return status: the Track status to restore when the item closes.

An answered item moves to Decisions with the human's words.

## Decisions

One entry per autonomous decision or human answer: time, question, answer, evidence, how to undo it, Track.

## Events

Append-only, one line per gate exit:

`<time> <gate> <exit> — <Track or scope>; event <source> sent <send time>; next: <route>`

`event` identifies the event the turn handled, so a duplicate finds it already recorded. `next` is advisory; the router recomputes it.
