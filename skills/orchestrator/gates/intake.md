# Intake

## Entry Guard

The router selected this gate: no run exists, or a human message asks for new work.

## Inputs

- the human request and every thread, issue, spec, or PR it names
- this thread's own work in progress, if any
- the open run's Charter and Ledger, if a run exists
- [the host binding](../references/hosts.md)

## Boundary

Intake owns one decision per request: orchestrate or stay a single thread, and the Track list. It writes no code and starts no thread.

## Bounded Action

1. **Capability check.** A host that cannot spawn a thread in another repo or send between threads cannot orchestrate: exit `single_thread`.
2. **Orchestrate or not.** Name the scopes (one repo-sized change each), how they depend on each other, and the expected size of the change. Weigh only scope coupling and size:

   | Scopes | Size | Route |
   | --- | --- | --- |
   | Many, cross-dependent | Large | orchestrate |
   | Many | Small | single thread |
   | One | Large | single thread |

   Size is the expected change. PR count and a guess about whether the work fits one context window decide nothing. Inside an open run, new work always becomes Tracks or Workers, and a request a live Track already covers adds nothing.
3. **Split.** One Track per scope: a short name, its repo, its base branch, its scope boundaries, and the Tracks whose PRs or deploys it needs first. Scopes that depend on each other in a cycle merge into one Track. A small code change outside every Track is a small Track in the owning repo. Read-only legwork is a Worker, not a Track. A thread the human names joins as an adopted Track.
4. **Own work.** When this thread already holds work in progress for one scope, that scope becomes a Track started by forking this thread, with a short handoff in its row: what is done, what is next, open questions. This thread then becomes the Orchestrator.
5. **Write.** With no run, create `.orchestrator/<run>/ledger.md` with its Run section (state `open`) and the exit criteria from the request. Add each Track as `proposed`, marked `fork`, `adopt <thread>`, or `new`. A human hold ("later") marks its Track `parked`.

## Invariants

- One logged decision per request, with its evidence. Intake never asks the human to choose a route.
- Every Track has exactly one scope and one repo, and the dependency graph has no cycle.

## Completion Evidence

- a Decisions entry for orchestrate or single thread
- per scope: a `proposed` Track row, a Worker Events line, or an `already_tracked` note

## Declared Exits

- `complete` `orchestrate`: the Tracks are `proposed` in the open run.
- `no-op` `already_tracked`: live Tracks already cover the request.
- terminal `single_thread`: only with no open run. Do the work in this thread as a normal coding thread. Invoke this skill again when it grows into large, cross-dependent work across repos.

## Handoff and Re-entry

Write the Ledger rows and one Events line per [the Ledger contract](../references/ledger.md), then re-enter [the router](router.md). After `single_thread`, write no run files and stop using this skill.
