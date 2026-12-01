# Ship

## Entry Guard

The router selected this gate: a Track is `merged`, or `verified` with a Charter target still undeployed.

## Inputs

- the Track row and its merged commit
- the Charter: deploy targets per repo in order, their deploy and guard commands, human gates, secret stores
- the Ledger: other Tracks `deploying` to the same target

## Boundary

Ship owns starting deploys of merged work. A Worker watches each deploy until it is live; Listen records its result.

## Bounded Action

1. **Next target.** Take the first undeployed target for the Track's repo in Charter order. A repo with no target: `verified` with evidence `merged; no deploy target`.
2. **Gate.** A production deploy, infrastructure that costs money, or a production data deletion outside an approved merged migration, without a logged approval, becomes a Needs-you gate item (`gated (Nn)`, naming the current status as its return status) and waits.
3. **Guard.** One deploy at a time per target: another deploy to the same target running (the Ledger or the target's guard command shows it) exits `no-op`. Deploys to different targets run in parallel.
4. **Secrets.** Read a needed secret from the Charter's secret stores. A new secret you generate goes into the project's store. A secret only the human holds goes through the secret request capability, else a Needs-you access item.
5. **Deploy.** Write `deploying <target>` to the Ledger, start the deploy, and hand the wait to a Worker that reports the live version or the failure.

## Invariants

- No overlapping deploys to one target.
- No gated deploy without the human's logged approval.

## Completion Evidence

- per Track: the target, the deploy run, and its watching Worker, or the Needs-you id that holds it

## Declared Exits

- `complete` `deploying`: the deploy runs and a Worker watches it.
- `complete` `no_target`: the Track is `verified` without a deploy.
- `checkpoint` `gated`: a Needs-you item holds the target.
- `no-op` `target_busy`: another deploy to the target is running.

## Handoff and Re-entry

Write the Track row, Needs-you items, and one Events line per [the Ledger contract](../references/ledger.md), then re-enter [the router](router.md).
