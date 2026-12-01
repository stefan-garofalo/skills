# Technical Writing Invariants and Handoff Contract

Shared reference loaded by `router.md` and active gates. Contains no executable gate steps.

## Core Technical Invariants

- **Reader contract:** Every artifact aligns `reader + gap + claim + evidence + payoff`. Bound the claim by the people, conditions, and systems to which it applies. Place foundational premises and scope boundaries at the first point the reader needs them.
- **Component introduction:** Introduce each technical component at first use through its responsibility and effect using familiar words, and define any exact term the reader must recognize by explaining what it does. For multi-part mechanisms, map each part to responsibility, inputs, operation, outputs, and causal links. Distinguish independently varying concepts (execution state, domain outcome, evidence, route) instead of overloading one term.
- **Term alignment:** Keep exact terms stable across prose, tables, diagrams, and code examples.
- **Artifact invariant:** Introduce each structured artifact through its role in the mechanism. Explain the purpose, relationship, or invariant its visible fields cannot show alone; let field names and values carry literal meaning, and group the minimum references needed to prove the explanation.
- **Evidence bound:** Support behavior claims with inspected code, primary documentation, data, or observed output. Bound uncertain claims and name the check that would settle them. Establish generalization transfer with evidence, or narrow the claim.
- **Scenario:** Write each hypothetical example as an ordinary scenario starting from a concrete setup (such as `Suppose`), moving from starting state through mechanism to consequence. Audit the finished scenario with `$human-writing`'s Demonstration check. Reserve `observation` and baseline/change/prediction/observation structure for executed, measured, or recorded runs.
- **Decisions:** Include benefits, costs, exceptions, decision rules, exercises, or next actions only when they serve the reader's decision and available evidence supports them.
- **Ending:** Conclude with the strongest bounded implication the evidence supports, stated once, resolving the opening gap or naming a genuine next decision.

## Runtime Handoff Contract

- **Storage path:** `<target-dir>/WRITING-HANDOFF.md` in the same directory as the target article or draft.
- **Discovery rule:** Read the latest committed block per `Phase:` header in `<target-dir>/WRITING-HANDOFF.md`. Verify provenance by chaining `input_hash -> output_hash` from the current target file hash on disk back through upstream gates.
- **Category shape:**

```text
Phase: <contract | draft | strip-machinery | prose-pass | verify>
Status: <completed | skipped | repair_required | blocked | checkpoint | human_steering_required>
Scope: <target file path; genre: theory | tutorial | experience-report | product-docs | revision; register: eng-to-eng | formal>
Artifacts: <files created, updated, or inspected>
Validation: <checks run with exact pass/fail counts or command exit codes>
Editorial state: <claim/evidence bounds, open defects, skip justification, or pending decision>
Next suggested route: <advisory gate filename or terminal>
Blockers: <none | exact missing evidence, contradiction, or tool failure>
Resume identity: <target path | input_hash -> output_hash | genre | register>
```

Keep `Artifacts` and `Validation` separate. Record only state that current files on disk cannot reconstruct. `Next suggested route` is advisory and lowest authority. Use `none -> <hash>` when creating a new draft, and `<hash> -> <hash>` for read-only or no-op passes.

## Human Steering Terminal

`human_steering_required` is a terminal, non-success stop for actions beyond accepted scope, contradictions between evidence and the requested claim, or unresolved author decisions on genre, register, or meaning changes. Record the blocker, evidence, proposed action, and required decision in `<target-dir>/WRITING-HANDOFF.md`, then stop. The router keeps returning `human_steering_required` until the user explicitly authorizes continuation.
