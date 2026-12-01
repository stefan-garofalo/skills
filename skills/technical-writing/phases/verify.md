# Gate: Terminal Verification and Publication Readiness

## Entry Guard

Selected by `phases/router.md` when `prose-pass` has a fresh `completed` handoff (with verified 0-hit tell check) for the current draft hash and `verify` has no fresh `completed` handoff for that hash.

## Inputs

- Target draft on disk
- All latest phase blocks in `<target-dir>/WRITING-HANDOFF.md`
- [`../references/invariants.md`](../references/invariants.md)

## Bounded Work

Verify every mandatory obligation against the exact current file on disk before allowing `publication_ready`:

1. **Reader contract and structure:** Confirm `reader + gap + claim + evidence + payoff` agree, and foundational premises and scope boundaries appear before dependent reasoning.
2. **Mechanism and artifacts:** Confirm every mechanism part has clear responsibility and causal links, every structured artifact passes the **Artifact invariant**, and **Term alignment** holds across headings, tables, diagrams, code blocks, and prose.
3. **Evidence and examples:** Confirm primary sources back every behavior claim, uncertain non-example claims are bounded with a settling check, every example earns its place, and every hypothetical example passes the **Scenario** check.
4. **Theory and prose freshness:** Confirm `strip-machinery` (no leaked skill modes, no assumed machinery, no private plumbing) and `prose-pass` (`$human-writing` necessity audit + 0-hit tell check) still hold for the exact current draft revision.
5. **Ending:** Confirm the piece closes once on the strongest bounded implication supported by evidence.
6. **Repository build and lint check (when applicable):** If the draft lives inside a site or docs repository with lint/build scripts, run the narrowest validation (for example, `pnpm lint && pnpm build`) and confirm the target route compiles and prerenders cleanly. Record any environment blocker explicitly instead of claiming a pass.

## Invariants

- Never emit `completed` when any mandatory obligation fails or any upstream gate is stale against the current draft hash.
- On any failure, name the exact failing obligation and the earliest upstream gate responsible (`contract`, `draft`, `strip-machinery`, or `prose-pass`).

## Completion Evidence

- Pass/fail line for each of the 6 verification groups above against the current draft hash.
- Exact lint/build command output (or explicit `not-applicable` / environment blocker).

## Declared Exits

- `completed`: every mandatory obligation passes for the current draft hash (router returns `publication_ready`).
- `repair_required`: one or more obligations failed; name the exact defect and upstream gate (`contract`, `draft`, `strip-machinery`, or `prose-pass`).
- `checkpoint`: all checks pass and the workflow includes a planned author approval step before publishing or opening a PR.
- `blocked`: external build/tooling failure outside the draft prevents verification.
- `human_steering_required`: verification uncovers an unresolved contradiction between evidence and requested scope; record evidence, conflict, and required decision.

## Durable Handoff and Re-entry

Commit the `Phase: verify` block to `<target-dir>/WRITING-HANDOFF.md` with exact validation results and `<hash> -> <hash>` in `Resume identity`. Stop on `checkpoint`, `blocked`, or `human_steering_required`; otherwise stop or re-enter `SKILL.md` root router so it emits `publication_ready` or routes the repair cycle.
