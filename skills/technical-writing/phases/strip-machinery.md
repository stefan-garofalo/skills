# Gate: Theory Discipline and Machinery Strip

## Entry Guard

Selected by `phases/router.md` when a fresh draft exists and `strip-machinery` has no fresh `completed` or valid `skipped` handoff for the current draft hash.

## Inputs

- Target draft on disk
- Latest `contract` and `draft` blocks in `<target-dir>/WRITING-HANDOFF.md`
- [`../references/invariants.md`](../references/invariants.md)

## Skip Condition

Emit `Status: skipped` (with justification in `Editorial state`) only when the locked `genre` in `contract` is `product-docs` (documenting shipped software runtime behavior) or a first-person `experience-report` whose subject is a specific private run. Run the full strip for `theory`, `tutorial`, and general `revision` genres.

## Bounded Work

Audit every section, table, and FAQ to strip private implementation machinery while keeping transferable invariants:

1. **Remove leaked internal skill modes:** Delete any capitalized primitive, fallback branch, or duplicate FAQ representing "not using the pattern" that leaked from a private skill's intake mode switch. Refer to normal execution plainly (for example, `single thread` or `regular thread` instead of `Solo Thread`).
2. **Enforce prescriptive theory over assumed machinery:** Rewrite statements that treat pattern rules as built-in runtime behavior (`"Every task starts in..."`, `"the entry thread falls back to..."`) into explicit design guidance stating what the pieces are and how the reader configures them (`"Start in a regular thread..."`, `"Put all state in two Markdown files..."`).
3. **Anchor custom role names in familiar primitives:** Verify every introduced role maps explicitly to a runtime primitive readers already recognize (for example, state explicitly in both table and prose that `Workers` are short-lived subagents inside a thread).
4. **Keep invariants, cut private setup mechanics:** Retain transferable boundaries (for example, `"Each Track owns its branch from first commit through merge, so the Orchestrator never resolves code conflicts on a Track's behalf"`). Delete private choreography and bespoke taxonomies:
   - Cut setup-specific plumbing that adds no conceptual leverage (upstream rebase choreography, private secret-request channels, adapter-file prescriptions, optional niche branch conventions, verbatim source-thread matching mechanics).
   - Replace bespoke verification or process taxonomies with plain transferable terms (for example, `"end-to-end tests"` instead of a private multi-surface verification list).
   - Lowercase over-capitalized internal workflow nouns unless they are core named primitives of the pattern.
5. **Re-check term alignment:** Confirm every deleted or renamed term is updated consistently across headings, tables, prose, and examples.

## Invariants

- Zero unanchored custom role names or leaked private mode switches remain.
- Every behavior claim distinguishes what the reader configures from what a runtime guarantees.
- Transferable invariants remain intact after mechanical steps are cut.

## Completion Evidence

- Paragraph-and-table audit summary naming each stripped item (or confirming zero leaks found) and the updated draft hash.

## Declared Exits

- `completed`: draft stripped of private machinery and updated on disk with new hash recorded.
- `skipped`: genre is `product-docs` or `experience-report` with explicit justification recorded.
- `human_steering_required`: removing leaked machinery conflicts with an explicit claim or example the user asked to keep; record the conflict, proposed cut, and required decision.

## Durable Handoff and Re-entry

Commit the `Phase: strip-machinery` block to `<target-dir>/WRITING-HANDOFF.md` with `<input_hash> -> <output_hash>` in `Resume identity`. Stop on `human_steering_required`; otherwise stop or re-enter `SKILL.md` root router.
