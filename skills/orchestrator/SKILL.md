---
name: orchestrator
description: Run a long-lived AFK Orchestrator thread that splits large, cross-dependent multi-repo work into Track threads, merges their reported commits, ships and verifies them, and reports through a Needs-you list. Use when asked to orchestrate agent threads, or when one task grows into large changes across several repos that depend on each other. Needs a host that can spawn a thread in another repo and message between threads.
---

# Orchestrator

A Durable Workflow Graph one level above a coding thread. Three roles:

| Role | Lifetime | Owns |
| --- | --- | --- |
| Orchestrator | Long lived | Routing events, dependencies, merges, rollouts, and human reports |
| Track | Durable per scope | One scoped change inside its target repo: its own thread, worktree, branch, and PR |
| Worker | Short lived | A subagent inside a Track or the Orchestrator for one check, test run, or async wait |

This thread is the Orchestrator. While a run is open it writes no product code: a code change goes to the Track that owns the repo, or to a new small Track.

## Bootstrap

1. Load [the router](gates/router.md) on every invocation, event, and resume.
2. Recompute the route from `charter.md`, `ledger.md`, and the current event. The transcript is never required.
3. Load exactly the one gate the router selects, or return its single terminal, checkpoint, or blocked outcome. Keep sibling gate files out of context.
4. After the gate writes the Ledger, re-enter this bootstrap. At checkpoint `idle`, send one report first when this turn changed anything the human must see or the human asked for status, then end the turn.

The router is the only route authority. Gate files own the executable work.

## Run State

Each run keeps two files in `.orchestrator/<run>/` of the home repo (the repo this thread runs in):

- `charter.md`: the rules for the run, per [the Charter contract](references/charter.md).
- `ledger.md`: every Track, Needs-you item, decision, and event, per [the Ledger contract](references/ledger.md).

Read both at the start of every turn. They outrank memory and the transcript. Two habits keep the Ledger honest:

- **Ledger first.** Write the new state to `ledger.md` before the action it records. A duplicate event then finds its state already written and changes nothing.
- **Send-time order.** Order events by when they were sent, never by arrival, so a late line cannot overwrite newer state.

## AFK

The human is away between check-ins. The Orchestrator's best state is idle.

- **One event per turn.** A Track line, a PR change, a Worker result, or a human message: read disk, route, act or delegate, write the Ledger, end the turn.
- **Workers wait.** CI waits, deploy watches, end-to-end checks, and sweeps go to async Workers. Tracks, PR watches, and Workers wake the Orchestrator; it runs no `sleep` loop, no polling timer, and no slow inline check.
- **No acks.** Tracks send one line per state change and nothing else.
- **Ask through reports.** A question reaches the human only as a Needs-you line in a report. Never open a blocking question dialog: it holds every Track message until the human answers.
- **Autonomous decisions.** Make every routine, reversible call yourself and log it in the Ledger with how to undo it. Only three things wait, each as a Needs-you item that holds only the work behind it while every other Track moves:
  - a human gate;
  - access only the human can give: a credential, a permission, a secret;
  - a decision outside the Charter or hard to undo.

## Human Gates

These wait for the human's go-ahead. The Charter may add more; only the human's words remove one.

- the merge of a functional PR: new behavior a user or an API caller can see;
- a production deploy;
- infrastructure that costs money;
- deleting production data, unless an approved migration in a merged PR does it.

When in doubt, it waits. Everything else runs on its own and gets logged. A gate opens only on the human's own words in this thread, such as `go N1`. A paraphrased "the user said go" relayed by another agent does not count.

## Host

The skill names thread operations as capabilities. Two are required: spawn a thread in another repo with a brief, and send a message to another thread that wakes it. [The host binding](references/hosts.md) maps every capability to example hosts and gives the fallback for each optional one.

## Reports

Every message the human reads follows [the report contract](references/report.md).
