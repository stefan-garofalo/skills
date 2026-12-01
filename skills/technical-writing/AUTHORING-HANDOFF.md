# Authoring Handoff: `technical-writing`

Creator workflow record for converting `skills/technical-writing` into a Durable Workflow Graph using `$write-graph-based-skills` and `$writing-for-agents`. Separate from the target skill's runtime handoff (`<target-dir>/WRITING-HANDOFF.md`).

## Phase: qualify

```text
Phase: qualify
Status: completed
Scope: Convert skills/technical-writing from linear diagnostic skill to Durable Workflow Graph
Artifacts: Obligation Map (below)
Validation: All 8 mandatory obligations mapped to owner, evidence artifact, and audit criterion; graph authoring selected
Domain state: Convert mode; preserve model-invoked policy (allow_implicit_invocation: true); delegate upstream ideation/beats/shape and prose progression to companion skills without duplicating them
Next suggested route: model-state.md
Blockers: none
Resume identity: stefan-garofalo/skills | branch cursor/technical-writing-graph-e3be
```

### Obligation Map

| Obligation | Mandatory | Survives interruption | Evidence artifact | Owner | Audit criterion |
| --- | --- | --- | --- | --- | --- |
| Reader contract (`reader + gap + claim + evidence + payoff`), genre, register, upstream spine/shape | Yes | Yes | `beats.md`, `shape.md`, `WRITING-HANDOFF.md` (`contract`) | `contract.md` | Reader contract, genre, register, and prerequisite framing recorded; upstream artifacts fresh or revision skip justified |
| Primary-source verification of external claims | Yes | Yes | `WRITING-HANDOFF.md` (`contract` Validation) | `contract.md` | Every external tool/capability claim verified against primary docs/code/issues or explicitly bounded |
| Technical draft satisfying mechanism, term alignment, artifact invariant, scenario, decisions, ending, and MDX hygiene | Yes | Yes | Target draft on disk + `WRITING-HANDOFF.md` (`draft`) | `draft.md` | Draft hash recorded; all technical invariants in `references/invariants.md` checked |
| Theory discipline and private machinery strip | Yes (skippable for `product-docs` / `experience-report`) | Yes | Target draft + `WRITING-HANDOFF.md` (`strip-machinery`) | `strip-machinery.md` | Zero leaked internal skill modes, assumed runtime machinery, unanchored custom roles, or private plumbing; or valid skip justification |
| Semantic progression (`$human-writing`) + mechanical tell scrub + eng-to-eng wording pass | Yes | Yes | Target draft + `WRITING-HANDOFF.md` (`prose-pass`) | `prose-pass.md` | `$human-writing` audit passed, eng-to-eng pass applied (unless `formal`), post-rewrite tell grep returns 0 unexcused hits |
| Terminal completeness and repo build/lint check | Yes | Yes | `WRITING-HANDOFF.md` (`verify`) | `verify.md` | All 6 verification groups pass on current disk hash; repo lint/build passes or environment blocker explicitly recorded |
| Human steering boundary for out-of-scope or evidence-contradicted claims | Yes | Yes | `WRITING-HANDOFF.md` (`human_steering_required`) | All gates + `router.md` | Terminal stops and holds until direct user authorization resolves the decision |
| Zero duplication of `$writing-fragments`, `$writing-beats`, `$writing-shape`, `$human-writing` | Yes | Yes | `SKILL.md`, `phases/*.md`, `references/invariants.md` | Authoring audit | Companion skills invoked by name; their internal procedures are not restated |

Decision: **Graph authoring selected** (multi-step workflow with branching, conditional skip, repair cycles, checkpoints, and cold-resume obligations).

## Phase: model-state

```text
Phase: model-state
Status: completed
Scope: State table, gate table, graph layer, and human_steering_required reachability
Artifacts: State Table, Gate Table, Graph Layer (below)
Validation: Every mandatory obligation reachable; all topology forms defined; human_steering_required reachable from all 5 gates
Domain state: 5 executable gates + 4 stop outcomes (checkpoint, blocked, human_steering_required, publication_ready)
Next suggested route: define-authority.md
Blockers: none
Resume identity: stefan-garofalo/skills | branch cursor/technical-writing-graph-e3be
```

### State Table

| State ID | Meaning | Scope | Entry guard | Exit guard | Next states |
| --- | --- | --- | --- | --- | --- |
| `needs_contract` | Reader contract, upstream spine/shape, or primary sources incomplete/stale | Target brief + upstream docs | No fresh valid `contract` handoff or `verify` returned `repair_required -> contract` | Fresh `contract` handoff committed | `needs_draft`, `checkpoint`, `blocked`, `human_steering_required` |
| `needs_draft` | Draft missing or needs technical writing/revision | Target draft | Fresh `contract` and missing/stale `draft` or `verify` returned `repair_required -> draft` | Draft written and `draft` handoff committed with `input -> output` hash | `needs_strip`, `blocked`, `human_steering_required` |
| `needs_strip` | Draft not yet cleared of private machinery / leaked modes | Target draft | Chain-fresh `draft` and no chain-fresh `strip-machinery`, or `re-verify strip-machinery` flag | `strip-machinery` committed (`completed` or justified `skipped`) | `needs_prose`, `human_steering_required` |
| `needs_prose` | Draft not yet cleared by `$human-writing`, eng-to-eng pass, and 0-hit tell grep | Target draft | Chain-fresh `strip-machinery` and no chain-fresh `prose-pass` | `prose-pass` committed with 0-hit grep | `needs_verify`, `needs_strip`, `blocked`, `human_steering_required` |
| `needs_verify` | Draft ready for terminal obligation and repo build check | Target draft + repo | Chain-fresh `prose-pass` and no matching `verify` | `verify` committed (`completed`, `repair_required`, `checkpoint`, `blocked`, `human_steering_required`) | `publication_ready`, `needs_contract`, `needs_draft`, `needs_strip`, `needs_prose`, `checkpoint`, `blocked`, `human_steering_required` |
| `human_steering_required` | Terminal non-success state for scope/evidence/style conflict | Target run | Any gate detects out-of-scope change or contradiction | Explicit user authorization resolves required decision | Re-derived by `router.md` |
| `publication_ready` | Terminal success state | Target draft | `verify` `completed` matches current disk hash | N/A (terminal) | None |

### Gate Table

| Gate ID | Entry guard | Actor-like gate boundary owner | Internal delegation policy | Reconciliation rule | Outputs | Exit semantics | Durable handoff |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `contract.md` | Rule 3 (`repair -> contract`) or Rule 5 | `contract` gate | Delegates raw notes/spine/shape to `$writing-fragments`, `$writing-beats`, `$writing-shape` | Reconciles upstream files against reader contract and primary sources | `beats.md`, `shape.md` (when needed) | `completed`, `checkpoint`, `blocked`, `human_steering_required` | `WRITING-HANDOFF.md` (`Phase: contract`) |
| `draft.md` | Rule 3 (`repair -> draft`) or Rule 6 | `draft` gate | Delegates semantic drafting rules to `$human-writing` | Verifies technical invariants and MDX safety on saved draft | Target draft on disk | `completed`, `blocked`, `human_steering_required` | `WRITING-HANDOFF.md` (`Phase: draft`) |
| `strip-machinery.md` | Rule 3 (`repair -> strip-machinery`), Rule 4 (`re-verify`), or Rule 7 | `strip-machinery` gate | None (direct audit) | Re-checks term alignment after cuts | Stripped draft on disk | `completed`, `skipped`, `human_steering_required` | `WRITING-HANDOFF.md` (`Phase: strip-machinery`) |
| `prose-pass.md` | Rule 3 (`repair -> prose-pass`) or Rule 8 | `prose-pass` gate | Delegates necessity/cohesion audit to `$human-writing` | Re-runs tell grep after eng-to-eng pass; flags `re-verify strip-machinery` if new role/runtime claims appear | Polished draft on disk | `completed`, `blocked`, `human_steering_required` | `WRITING-HANDOFF.md` (`Phase: prose-pass`) |
| `verify.md` | Rule 9 | `verify` gate | None (runs verification + repo lint/build) | Checks all 6 obligation groups against current disk hash | Verification record | `completed`, `repair_required`, `checkpoint`, `blocked`, `human_steering_required` | `WRITING-HANDOFF.md` (`Phase: verify`) |

### Graph Layer

| Path | Branch condition | Cycle target | Skip condition | Checkpoint condition |
| --- | --- | --- | --- | --- |
| Baseline (`contract -> draft -> strip-machinery -> prose-pass -> verify -> publication_ready`) | `genre: revision` skips upstream `fragments`/`beats`/`shape` generation inside `contract` | `verify` `repair_required` cycles back to named upstream gate (`contract`, `draft`, `strip-machinery`, or `prose-pass`) | `strip-machinery` emits `skipped` for `product-docs` or `experience-report` | Planned author choice in `contract` (angle/scope/genre) or `verify` (pre-publish approval) |
| Prose re-strip cycle | `prose-pass` introduces a new role/runtime claim | `router.md` Rule 4 cycles back to `strip-machinery.md` | `register: formal` skips Sub-pass B inside `prose-pass.md` | N/A |
| Human steering stop | Any gate hits evidence contradiction or out-of-scope requirement | Resumes via `router.md` only after direct user authorization | N/A | Distinct from planned `checkpoint` |

## Phase: define-authority

```text
Phase: define-authority
Status: completed
Scope: Authority table, transitive input_hash -> output_hash chain freshness, and deterministic tie-breaks
Artifacts: phases/router.md, references/invariants.md
Validation: Every overlapping eligibility set resolves deterministically via ordered Rules 1-10; stale/out-of-scope/invalid handoffs excluded
Domain state: Transitive provenance chaining (input_hash -> output_hash) prevents prose-pass hash changes from looping back to strip-machinery while catching unrecorded disk edits
Next suggested route: write-router.md
Blockers: none
Resume identity: stefan-garofalo/skills | branch cursor/technical-writing-graph-e3be
```

## Phase: write-router

```text
Phase: write-router
Status: completed
Scope: Target root SKILL.md bootstrap and phases/router.md
Artifacts: skills/technical-writing/SKILL.md, skills/technical-writing/phases/router.md
Validation: SKILL.md holds zero executable gate bodies; router.md resolves every legal state to one flat gate under phases/ or one declared stop outcome; allow_implicit_invocation preserved
Domain state: All 5 flat gate paths match router outputs exactly
Next suggested route: write-phases.md
Blockers: none
Resume identity: stefan-garofalo/skills | branch cursor/technical-writing-graph-e3be
```

## Phase: write-phases

```text
Phase: write-phases
Status: completed
Scope: Flat target gate files under skills/technical-writing/phases/
Artifacts: phases/contract.md, phases/draft.md, phases/strip-machinery.md, phases/prose-pass.md, phases/verify.md
Validation: All 5 router-selected gate files exist; every file defines entry guard, inputs, bounded work/delegation, invariants, completion evidence, declared exits, durable handoff, and stop/re-entry; human_steering_required reachable from all 5 gates
Domain state: Zero executable gate bodies in SKILL.md or references/invariants.md
Next suggested route: define-handoffs.md
Blockers: none
Resume identity: stefan-garofalo/skills | branch cursor/technical-writing-graph-e3be
```

## Phase: define-handoffs

```text
Phase: define-handoffs
Status: completed
Scope: Runtime handoff contract, storage path, discovery rule, and exit coverage
Artifacts: references/invariants.md, phases/router.md, phases/*.md
Validation: Canonical categories preserved with workflow-specific Editorial state; storage at <target-dir>/WRITING-HANDOFF.md; discovery chains latest per-Phase input_hash -> output_hash; all completion/skip/repair/blocker/checkpoint/human_steering exits commit a handoff
Domain state: Irreducible state limited to genre, register, provenance hash chain, open claim bounds, and required human decisions
Next suggested route: verify-disclosure.md
Blockers: none
Resume identity: stefan-garofalo/skills | branch cursor/technical-writing-graph-e3be
```

## Phase: verify-disclosure

```text
Phase: verify-disclosure
Status: completed
Scope: Context-load trace, pointer resolution, sibling isolation, and reference purity
Artifacts: Context trace below
Validation: Single invocation loads SKILL.md -> phases/router.md -> one selected phases/<gate>.md (+ references/invariants.md when referenced); all 6 phase links and 1 reference link resolve; 0 sibling gates loaded; 0 gate bodies in SKILL.md or references/
Domain state: Trace verified: SKILL.md -> phases/router.md -> phases/strip-machinery.md (+ references/invariants.md)
Next suggested route: test-routes.md
Blockers: none
Resume identity: stefan-garofalo/skills | branch cursor/technical-writing-graph-e3be
```

## Phase: test-routes

```text
Phase: test-routes
Status: completed
Scope: 10-scenario route matrix including stale, out-of-scope, and invalid subcases
Artifacts: Route Matrix (below)
Validation: 10/10 scenarios match after 1 design repair (caught and fixed hash-invalidation loop between strip-machinery and prose-pass by adding transitive input_hash -> output_hash chain freshness in router.md and invariants.md)
Domain state: All mismatches repaired and re-verified
Next suggested route: audit.md
Blockers: none
Resume identity: stefan-garofalo/skills | branch cursor/technical-writing-graph-e3be
```

### Route Matrix (ten scenarios)

| Scenario | Predicted route (record first) | Derived route (apply contracts) | Match | Repair if mismatch |
| --- | --- | --- | --- | --- |
| Baseline path (`contract` -> `draft` H1 -> `strip-machinery` H1->H2 -> `prose-pass` H2->H3 -> `verify` H3->H3) | `contract` -> `draft` -> `strip-machinery` -> `prose-pass` -> `verify` -> `publication_ready` | Initial draft looped `prose-pass -> strip-machinery` when draft hash changed H2->H3; after repair, transitive `input_hash -> output_hash` chain derives `verify.md` -> `publication_ready` | Yes (after repair) | Added transitive `input_hash -> output_hash` chain freshness in `references/invariants.md` and `phases/router.md` and re-derived |
| Branch path (`genre: product-docs` after `draft` H1) | `strip-machinery.md` emits `skipped` (H1->H1), then `prose-pass.md` | Rule 7 -> `strip-machinery.md` -> `skipped` (H1->H1) -> Rule 8 -> `prose-pass.md` | Yes | N/A |
| Repair cycle (`verify` emits `repair_required` naming `draft` on H3) | `draft.md` | Rule 3 matches latest `verify` `repair_required` -> `draft.md` | Yes | N/A |
| Planned human checkpoint (`contract` emits `checkpoint` for opening angle choice) | Stop with `checkpoint` | Rule 2 matches unresolved `checkpoint` -> stops cleanly until user chooses | Yes | N/A |
| Human steering terminal (`contract` emits `human_steering_required` on contradicted claim; re-entered before and after user authorization) | Stop with `human_steering_required` before reply; `contract.md` after authorization | Rule 1 returns `human_steering_required` until direct user authorization arrives, then re-derives `contract.md` | Yes | N/A |
| Cold resume (new session opens with `draft` H1 and `strip-machinery` H1->H2 on disk, zero chat history) | `prose-pass.md` | Router reads disk hash H2 + `WRITING-HANDOFF.md`; Rules 1-7 satisfied -> Rule 8 selects `prose-pass.md` | Yes | N/A |
| Stale / out-of-scope / invalid artifact: (a) external manual edit changes disk H3->H4 (stale); (b) handoff targets another file (out-of-scope); (c) `prose-pass` omits grep result (invalid) | (a) `draft.md`; (b) `contract.md`; (c) `prose-pass.md` | (a) H4 breaks hash chain -> Rule 6 selects `draft.md`; (b) out-of-scope handoff ignored -> Rule 5 selects `contract.md`; (c) invalid `prose-pass` rejected -> Rule 8 selects `prose-pass.md` | Yes | N/A |
| Contradictory suggested route loses to evidence (`prose-pass` suggests `publication_ready` while `verify` has not run on H3) | `verify.md` | Authority table ranks disk/handoff above advisory suggestion -> Rule 9 selects `verify.md` | Yes | N/A |
| Narrower executor substitution (`contract.md` delegates spine to `$writing-beats` and `prose-pass.md` delegates necessity audit to `$human-writing`) | Gate boundary retains reconciliation, validation, and handoff ownership | `contract.md` reconciles `beats.md` against reader contract; `prose-pass.md` runs post-audit tell grep and commits `WRITING-HANDOFF.md` | Yes | N/A |
| Premature completion rejected by terminal guard (`verify` checks H3, finds 1 remaining tell hit or failing `pnpm build`) | `repair_required` -> `prose-pass.md` (tell hit) or `blocked` (external build failure), never `publication_ready` | `verify.md` invariant blocks `completed`; Rule 3 routes `repair_required` to `prose-pass.md` | Yes | N/A |

## Phase: audit

```text
Phase: audit
Status: completed
Scope: Terminal completeness, no-op pruning, pointer resolution, and package validation
Artifacts: SKILL.md, AUTHORING-HANDOFF.md, references/invariants.md, phases/router.md, phases/contract.md, phases/draft.md, phases/strip-machinery.md, phases/prose-pass.md, phases/verify.md, agents/openai.yaml
Validation: All 8 mandatory obligations verified reachable and terminal-guarded; 10/10 route scenarios pass; all relative links resolve on disk; zero duplicate rules from writing-fragments/writing-beats/writing-shape/human-writing; no-op check passed (no generic model-default filler); openai.yaml valid YAML
Domain state: audit_complete
Next suggested route: none
Blockers: none (note: no automated skills-linter binary is installed in this VM; structural, link, YAML, and route checks verified directly)
Resume identity: stefan-garofalo/skills | branch cursor/technical-writing-graph-e3be
```
