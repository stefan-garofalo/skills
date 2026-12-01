# Gate: Technical Draft and Revision

## Entry Guard

Selected by `phases/router.md` when `contract` is fresh and the target draft is missing, requires technical revision, or was returned by `verify` for a mechanism, artifact, scenario, evidence, term-alignment, or ending defect.

## Inputs

- Fresh `contract` handoff in `<target-dir>/WRITING-HANDOFF.md`
- Upstream `shape.md` / `beats.md` (if present) or existing target draft
- [`../references/invariants.md`](../references/invariants.md)

## Bounded Work and Delegation

Draft or revise the target file so every technical invariant holds while leaving machinery-stripping and final voice polish to their dedicated gates:

1. **Apply `$human-writing` during drafting:** Let semantic progression and the deletion test override any rigid outline; adapt, merge, reorder, or omit sections when conceptual dependency demands it.
2. **Satisfy all technical invariants in [`../references/invariants.md`](../references/invariants.md):**
   - Introduce each component at first use through its responsibility and effect, mapping multi-part mechanisms to responsibility, inputs, operation, outputs, and causal links.
   - Keep independently varying concepts distinct (execution state, domain outcome, evidence, route) and keep exact terms aligned across prose, tables, diagrams, and code.
   - Apply the **Artifact invariant** to every structured file, schema, or report shown.
   - Attach the minimum necessary examples to the claims they prove; write hypothetical walkthroughs using the **Scenario** rule (`Suppose` setup -> starting state -> mechanism -> consequence) and reserve `observation` and baseline/change/prediction/observation for executed or measured runs.
   - Include benefits, costs, exceptions, and decision rules only when they serve a reader decision and evidence supports them.
   - Close with the **Ending** invariant: strongest bounded implication supported by evidence, stated once.
3. **Apply publication format hygiene:** When targeting MDX or Markdown rendered by a site build (such as `next-mdx-remote`), wrap angle-bracket placeholders (for example `` `<PR>` `` or `` `<commit>` ``) in inline code so parsers never treat them as JSX tags, and satisfy repository frontmatter contracts.
4. **Reconcile:** Verify the saved file compiles cleanly if a quick build/parse check is available, and compute the current draft hash for the handoff.

## Invariants

- Every section carries one reader-facing job and answers the question raised by the preceding section.
- No speculative claims appear without an explicit uncertainty bound and settling check.
- Dedicated machinery-strip and peer-register passes remain separate in downstream gates so technical accuracy settles first.

## Completion Evidence

- Target draft file written on disk with fresh hash recorded.
- Component introduction, term alignment, artifact invariant, scenario rule, evidence bound, and ending checked against the draft.

## Declared Exits

- `completed`: target draft written and passes all technical drafting checks.
- `blocked`: missing technical detail or source evidence prevents completing an accurate mechanism explanation.
- `human_steering_required`: drafting uncovers a claim disproved by evidence or a revision that alters accepted meaning beyond scope; record evidence, proposed change, and required decision.

## Durable Handoff and Re-entry

Commit the `Phase: draft` block to `<target-dir>/WRITING-HANDOFF.md` with `<previous_hash or none> -> <new_hash>` in `Resume identity`. Stop on `blocked` or `human_steering_required`; otherwise stop or re-enter `SKILL.md` root router.
