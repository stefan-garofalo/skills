# Authoring Handoff: `orchestrator`

Creator record for `skills/orchestrator`, written with `$write-graph-based-skills` and `$writing-for-agents`. Separate from the runtime handoff (`.orchestrator/<run>/ledger.md`). Gate files live in `gates/` instead of the prescribed flat directory name, so the skill reads as one workflow with no inner stages; the structure is otherwise unchanged (flat, one router, one file per gate).

## Step: qualify

```text
Status: completed
Scope: Create a standalone, host-agnostic Orchestrator graph from a private predecessor skill
Artifacts: obligation map below
Validation: every obligation has owner, evidence, audit criterion; multi-turn and resumable, so a graph
Domain state: user-invoked by policy (agents/openai.yaml allow_implicit_invocation: false); description carries narrow triggers for hosts without that policy
Blockers: none
```

| Obligation | Owner | Evidence artifact | Audit criterion |
| --- | --- | --- | --- |
| Orchestrate only coupled, large work | intake | Decisions entry | coupling × size table applied; else `single_thread` |
| Rules survive compaction | charter | `charter.md` | every section filled; gates ≥ four |
| One Track per scope, no cycles | intake | Track rows | one repo and scope each; cycles merged |
| Every Track proven started | spawn, listen | start-check Worker, Events | silent Track goes `proposed` then `blocked` |
| Only reported commit merges | merge | `merged @ <commit>` | head unchanged, checks clean, approval for functional PRs |
| One deploy per target | ship | `deploying <target>` | guard checked before start |
| Live verification | verify, listen | `verified <target>` with method, version, result | no `verified` without live evidence |
| Human gates open only on human words | listen | Decisions with quoted words | relayed "go" rejected |
| Run closes only when done | settle | exit criteria with evidence | every Track `settled`, every criterion held |

## Step: model-state and define-authority

```text
Status: completed
Artifacts: gates/router.md (precedence, authority, hold rule), references/ledger.md (status machine)
Validation: every Track status has exactly one router row or waits on an event (gated, stalled, blocked, parked, launched, working, deploying, verifying)
Domain state: authority = current event > Ledger/Charter + live PR/deploy state > latest Events line > suggestion; ties by send time; hold rule stops no-op loops
Blockers: none
```

Topology: path intake → charter → spawn → listen → merge → ship → verify → settle; branch `single_thread`, gated merge or deploy; cycles defect → `working` → `ready`, several targets ship ↔ verify; skip `done` Tracks and repos with no target; checkpoints `gated (Nn)` and `idle`.

## Step: write-router, write-gates, define-handoffs, verify-disclosure

```text
Status: completed
Artifacts: SKILL.md, gates/{router,intake,charter,spawn,listen,merge,ship,verify,settle}.md, references/{ledger,charter,report,track-brief,hosts}.md
Validation: each gate has entry guard, inputs, boundary, bounded action, invariants, completion evidence, declared exits, handoff; every exit writes ledger.md with one Events line; all links resolve; every reference reachable from root, router, or a gate; router targets = gate files
Domain state: the Ledger is the only durable handoff; discovery rule in router Run Discovery
Blockers: none
```

Context trace for a `ready` line: SKILL.md → gates/router.md (+ ledger and charter contracts) → gates/listen.md; re-entry → gates/router.md → gates/merge.md. Sibling gates stay unloaded.

## Step: test-routes

```text
Status: completed
Validation: 9/9 rows match after repairs listed
Blockers: none
```

| Scenario | Predicted | Derived | Match | Repair |
| --- | --- | --- | --- | --- |
| Main path | intake → charter → spawn → idle; lines → listen → merge → ship → verify → settle → `run_closed` | same, via rows 3, 5, 6, 7, 8, 9, 10, 11, 4 | Yes after repair | `done` Tracks hit row 9 for deploy: rows 9 and 11 now require a merged commit / no target left |
| Branch path | one large scope → `single_thread` | row 3 → intake terminal | Yes | |
| Repair cycle | failed live check → Track `working` → new `ready` → merge | listen sets `working`; new line → row 7 → row 8 | Yes | |
| Human checkpoint | functional PR → `gated (N1)`, others keep moving; "go N1" → merge | merge `checkpoint gated`; row 12 idle; reply → listen restores `ready` → row 8 with logged approval | Yes | |
| Cold resume | new thread reads disk, takes over, continues | discovery picked no run (Ledger named old thread) | Yes after repair | discovery falls back to the only `open` run; row 6 `taken_over`; status request now reported |
| Stale / out-of-scope / invalid | late `ready`, foreign thread, unknown commit change nothing | listen freshness rules; invalid commit sent back | Yes after repair | added send-time-before-last-line, out-of-scope, and commit-not-on-PR rules |
| Suggestion loses to evidence | Events `next: merge`, head moved → Track back to `working` | merge head check | Yes | |
| Narrower executor | Workers run start checks, deploy watches, live checks; gates keep Ledger writes | spawn, ship, verify start Workers; listen records results | Yes | |
| Premature completion | parked or gated Track blocks close | row 11 needs every Track `settled`; settle checks every exit criterion | Yes after repair | merge `no-op` looped on pending checks: added hold rule; silent relaunch looped: second silence → `blocked` |

## Step: audit

```text
Status: completed
Validation: quick_validate.py (Codex skill-creator) "Skill is valid!"; link and reachability script: 0 broken, 0 unreachable; forbidden-term grep: 0 hits; no-op test removed restated defaults
Domain state: Markdown cannot enforce exclusive writers or atomic Ledger writes; one Orchestrator per run is a written contract (row 6 takeover rewrites the address)
Blockers: none
```
