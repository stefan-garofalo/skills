# Technical Writing Router

## Selection Condition

Load on every entry and cold resume before any gate. Derive the route from current disk evidence and committed handoffs without relying on transcript continuity.

## Evidence Authority

| Signal | Priority | Admissible when |
| --- | --- | --- |
| Current direct evidence | 1 | Target file content and hash on disk, fresh grep/build output, or explicit user steering reply |
| Fresh workflow-native artifacts | 2 | `fragments.md`, `beats.md`, `shape.md`, or target draft matches active scope and target |
| Committed handoff (`WRITING-HANDOFF.md`) | 3 | Intact block whose `Scope` matches active target, genre, and register, and whose `input_hash -> output_hash` chains unbroken to the current disk hash |
| Suggested route | 4 | Advisory only; loses to any higher signal |

Freshness, scope, and validity rules:
- **Chain-fresh:** A gate block is fresh for current disk hash `H` when either (a) its `output_hash == H`, or (b) an unbroken sequence of valid downstream gate blocks (`strip-machinery`, `prose-pass`, `verify`) chains from its `output_hash` to `H` (`step[i].output_hash == step[i+1].input_hash` ending at `H`) with no `re-verify` flag. Any unrecorded edit on disk breaks the chain and marks affected gates stale.
- **Out of scope:** Any handoff targeting another file path, genre, or register loses eligibility.
- **Invalid:** Any handoff missing required `Validation` evidence (such as `prose-pass` without a tell-grep result or `verify` without obligation checks) loses eligibility.

## Deterministic Route Selection

Inspect `<target-dir>/WRITING-HANDOFF.md` and target files on disk. When multiple guards match, select the earliest matching rule below:

1. Latest handoff has `Status: human_steering_required` and no newer direct user authorization resolves its required decision -> stop with `human_steering_required`.
2. Latest handoff has `Status: checkpoint` and no newer user reply settles the checkpoint choice -> stop with `checkpoint`.
3. Latest `verify` handoff for the current disk hash has `Status: repair_required` naming an upstream gate (`contract`, `draft`, `strip-machinery`, or `prose-pass`) with no newer `completed` handoff after that repair notice -> select the named gate.
4. Latest `prose-pass` handoff has `Editorial state: re-verify strip-machinery` for the current disk hash with no newer `strip-machinery` handoff -> select `strip-machinery.md`.
5. No fresh, valid `contract` handoff exists for this target and scope (or required primary-source evidence is unverified) -> select `contract.md`.
6. Target draft is missing on disk, or `draft` has no chain-fresh `completed` handoff for the current contract/revision scope -> select `draft.md`.
7. `strip-machinery` has no chain-fresh `completed` or valid `skipped` handoff for the current disk hash -> select `strip-machinery.md`.
8. `prose-pass` has no chain-fresh `completed` handoff (with verified 0-hit tell check) for the current disk hash -> select `prose-pass.md`.
9. `verify` has no `completed` handoff with `output_hash == current disk hash` covering every mandatory obligation -> select `verify.md`.
10. `verify` has a valid `completed` handoff matching the current disk hash -> stop with `publication_ready`.

## Output

Return exactly one flat gate path under `phases/` (`contract.md`, `draft.md`, `strip-machinery.md`, `prose-pass.md`, or `verify.md`), or one stop outcome (`checkpoint`, `blocked`, `human_steering_required`, `publication_ready`), citing the inspected artifacts, hash chain, and resolved conflicts.
