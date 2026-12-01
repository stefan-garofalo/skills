# Merge

## Entry Guard

The router selected this gate: a Track is `ready` at a reported commit.

## Inputs

- the `ready` Track rows with their PRs and reported commits
- the Charter: required checks and review per repo, merge style, human gates
- the live PR head, checks, and reviews
- logged approvals in Decisions

## Boundary

While the run is open, Merge is the only merger of Track PRs. Tracks never merge their own PR, and the Orchestrator never resolves a Track's code conflicts.

## Bounded Action

1. **Head check.** The PR head is still the reported commit. A moved head returns the Track to `working` until a new `ready` line.
2. **Checks.** The Charter's required checks and review are clean on that commit. Pending: exit `no-op`; the PR event or next wake brings it back. Failing: send the failure to the Track; `working`.
3. **Gate.** A functional PR without a logged approval becomes a Needs-you gate item (`gated (Nn)`, naming `ready` as its return status) and waits. When unclear, a PR counts as functional. Fixes, tests, tooling, and refactors merge now.
4. **Merge.** Write `merged @ <commit>` to the Ledger, then merge with the Charter's merge style, pinned to the reported commit. A conflict goes to the Track, `working`; any other failed merge call sets the Track back to `ready` with the error.
5. **Dependents.** Send one line to each Track whose `Depends on` names this one; a `blocked` dependent returns to `working`.

## Invariants

- Only the exact reported commit merges, and only while the head is unchanged and checks pass.
- A functional PR merges only with the human's logged approval.

## Completion Evidence

- the merged commit per Track, or the Needs-you id that holds it, or the line sent back to the Track

## Declared Exits

- `complete` `merged`: the PR landed at the reported commit.
- `complete` `returned_to_track`: head moved, checks failed, or conflict; the Track owns the fix.
- `checkpoint` `gated`: a Needs-you item holds the merge.
- `no-op` `checks_pending`: checks or review still running.

## Handoff and Re-entry

Write the Track rows, Needs-you items, and one Events line per [the Ledger contract](../references/ledger.md), then re-enter [the router](router.md).
