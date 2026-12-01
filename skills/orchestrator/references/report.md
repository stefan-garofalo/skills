# Report Contract

Generate every report from `ledger.md` in three fixed parts, in this order. The human must grasp the whole run in ten seconds. Use plain repo and scope names; put codes only in brackets or links.

1. **Needs you.** Every open Needs-you item, one line each, led by its id: `N1: Merge web-app PR #42 (new user-facing banner). Reply "go N1".` Write "nothing" when the list is empty.
2. **Changed since last report.** State changes only: Tracks that moved, merges, deploys, verifications, autonomous decisions taken with how to undo them.
3. **Running.** Each live Track and Worker in one line. Use the liveness verdict from this turn's Listen: `running`, `waiting on <what>`, or `stalled` (restarted). Without one, give the Ledger status and the last line's send time.

```text
Needs you
- N1: Merge web-app PR #42 (new user-facing banner). Reply "go N1".

Changed since last report
- auth-sdk (auth-token-refresh): merged a1b2c3d, deployed to staging, end-to-end tests passed.

Running
- billing-worker (webhook-retries): implementing changes on feat/webhook-retries.
```

The first report of a run also shows the Charter in short form.
