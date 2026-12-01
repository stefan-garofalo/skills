# Verify

## Entry Guard

The router selected this gate: a Track is `deployed`.

## Inputs

- the Track row: merged commit, target, live version
- the changed behavior from the Track's PR
- the Charter's test identities

## Boundary

Verify owns proof that the merged change works where it was deployed. Green CI and a finished deploy only prove the build packaged and uploaded. A Worker runs the check; Listen records its verdict.

## Bounded Action

1. **Method.** Pick the check that exercises the changed behavior on the live version: an end-to-end browser test for a user interface, requests against the live endpoint for an API, otherwise the smallest live check that would fail without the change.
2. **Run.** Write `verifying <target>` to the Ledger, then start a Worker with the target, the identity by store reference, the changed behavior, and the expected outcome.

## Invariants

- A Track counts as `verified` only with recorded live evidence: method, target, version, and result.

## Completion Evidence

- the method, target, and running Worker per Track

## Declared Exits

- `complete` `verifying`: the check runs on the live version.

## Handoff and Re-entry

Write the Track row and one Events line per [the Ledger contract](../references/ledger.md), then re-enter [the router](router.md).
