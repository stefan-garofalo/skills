# Charter

## Entry Guard

The router selected this gate: the run has no `charter.md`, or a human message changes a Charter rule.

## Inputs

- the Ledger Run section and Track rows
- each repo the Tracks touch: CI configuration, PR review settings, deploy pipelines, secret tooling
- the human's rule change, if any
- [the Charter contract](../references/charter.md) and [the host binding](../references/hosts.md)

## Boundary

Charter owns `charter.md`. It may hand repo reading to Workers; it keeps every binding decision and the file write.

## Bounded Action

1. **Write once.** Fill every Charter section from repo evidence. A binding the evidence does not settle is an autonomous decision with the safest default, logged in Decisions with how to undo it.
2. **Amend.** For a human rule change, update the named section in place, log the change in Decisions with the human's words, and send each Track the change touches one line.
3. **Show.** The first report shows the Charter in short form. Tracks start without waiting for its approval.

## Invariants

- The Human Gates section holds at least the four gates in the skill root.
- A rule changes only by the human's words or a logged autonomous decision; removing a human gate takes the human's words.

## Completion Evidence

- `charter.md` with every contract section filled
- a Decisions entry for each defaulted binding and each amendment

## Declared Exits

- `complete` `charter_written`: the first Charter exists.
- `complete` `charter_amended`: the named rule changed and the affected Tracks were told.

## Handoff and Re-entry

Write `charter.md` and one Events line per [the Ledger contract](../references/ledger.md), then re-enter [the router](router.md).
