# Gate: Contract, Upstream Spine, and Evidence

## Entry Guard

Selected by `phases/router.md` when no fresh, valid `contract` handoff exists for the target scope, when upstream structure (`beats.md`, `shape.md`) is missing for a new piece, when external claims lack primary-source evidence, or on a `repair_required` route from `verify`.

## Inputs

- User brief and any existing target draft
- Existing `fragments.md`, `beats.md`, `shape.md`, and `<target-dir>/WRITING-HANDOFF.md`
- [`../references/invariants.md`](../references/invariants.md)

## Bounded Work and Delegation

Own the reader contract, scope boundaries, genre/register lock, and primary-source reconciliation:

1. **Lock the contract:** Define `reader + gap + claim + evidence + payoff`, foundational prerequisites, falsifying evidence, `genre` (`theory`, `tutorial`, `experience-report`, `product-docs`, or `revision`), and `register` (`eng-to-eng` by default for engineering articles and tutorials unless the genre requires formal prose).
2. **Delegate upstream structure without duplicating companion rules:**
   - Need raw ideation -> invoke `$writing-fragments` for `fragments.md`.
   - Need an ordered spine -> invoke `$writing-beats` for `beats.md`. Enforce for `theory` and `tutorial` genres: open Beat 1 on a plain conceptual claim and explicit prerequisite pattern; exclude personal diary narration, calendar timelines, and private project logs.
   - Need a page plan -> invoke `$writing-shape` for `shape.md`. Order sections by conceptual dependency (`promise -> context -> mechanism -> example -> tradeoff -> takeaway` as a diagnostic sequence only). Elevate the lowest-barrier prerequisite or capability early so readers see how little setup is required.
   - Revising an existing draft with intact structure -> preserve existing structure and intended meaning; skip fragment/beat/shape generation.
3. **Verify claims against primary sources:** Inspect code, official documentation, upstream issues, or observed runs for every external tool, harness, or behavior claim before drafting. Bound any claim that remains uncertain and name the check that would settle it.
4. **Reconcile delegated artifacts:** Confirm upstream `beats.md` and `shape.md` match the locked `reader + gap + claim + evidence + payoff` contract and genre rules before committing the handoff.

## Invariants

- Foundational premises and scope boundaries sit before any dependent reasoning.
- Every external capability or tool table cites verified primary sources.
- Approved meaning on revisions stays intact unless evidence or the user explicitly changes it.

## Completion Evidence

- Reader contract, genre, register, and prerequisite framing are recorded.
- Fresh `beats.md` and `shape.md` exist (or revision skip is justified).
- Every external claim has primary-source verification or an explicit uncertainty bound.

## Declared Exits

- `completed`: contract, upstream structure, and primary-source checks are fresh and reconciled.
- `checkpoint`: opening angle, claim scope, or genre requires planned author selection before drafting.
- `blocked`: required source repo, docs, or brief material is unreachable.
- `human_steering_required`: inspected evidence contradicts the requested claim or requires changing accepted scope; record evidence, conflict, proposed narrowing, and required decision.

## Durable Handoff and Re-entry

Commit the `Phase: contract` block to `<target-dir>/WRITING-HANDOFF.md` using the schema in [`../references/invariants.md`](../references/invariants.md). Stop on `checkpoint`, `blocked`, or `human_steering_required`; otherwise stop or re-enter `SKILL.md` root router.
