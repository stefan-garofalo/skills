---
name: technical-writing
description: Plan, draft, strip, polish, and verify technical articles, explanations, and tutorials. Use when turning raw notes, beats, or a shape into publication-ready technical prose, or revising an existing technical draft.
---

# Technical Writing

Build every artifact around **reader + gap + claim + evidence + payoff**.

## Quick Start

1. Load [`phases/router.md`](phases/router.md) first.
2. Inspect the target draft, upstream artifacts (`fragments.md`, `beats.md`, `shape.md`), and `<target-dir>/WRITING-HANDOFF.md`. Re-derive the route on every entry, including cold resume.
3. Load exactly one phase selected by the router. Keep sibling phase files out of context.
4. Complete that gate's bounded work and validation, then commit its durable handoff to `<target-dir>/WRITING-HANDOFF.md`.
5. Stop on a checkpoint, blocker, or `human_steering_required`. Otherwise re-enter this root router.

## Companion Skills

Delegate upstream structure and prose craft to companion skills instead of duplicating their rules here:

- Raw ideation -> `$writing-fragments`
- Ordered reader spine -> `$writing-beats`
- Page structure and format decisions -> `$writing-shape`
- Semantic progression, cohesion, necessity audit, antithesis/epanorthosis -> `$human-writing`

## Phase Files

- [`phases/router.md`](phases/router.md): derive the single next gate or stop outcome from current evidence.
- [`phases/contract.md`](phases/contract.md): lock reader contract, genre, register, upstream spine/shape, and primary-source evidence.
- [`phases/draft.md`](phases/draft.md): draft or revise the technical body against mechanism, artifact, scenario, and ending invariants.
- [`phases/strip-machinery.md`](phases/strip-machinery.md): strip leaked internal skill modes, assumed runtime machinery, and private setup mechanics.
- [`phases/prose-pass.md`](phases/prose-pass.md): run `$human-writing` necessity audit, mechanical tell scrub, eng-to-eng wording pass, and zero-hit tell check.
- [`phases/verify.md`](phases/verify.md): verify every mandatory technical, prose, and repository build obligation before completion.

Shared technical invariants and the runtime handoff schema live in [`references/invariants.md`](references/invariants.md).

## Stop Conditions

- After a selected phase writes its handoff to `<target-dir>/WRITING-HANDOFF.md`, stop or re-enter this root router. Never jump directly to a sibling phase.
- Stop on `checkpoint`, `blocked`, or `human_steering_required` after committing the handoff.
- Claim `publication_ready` only after `verify` passes every mandatory obligation against the exact current draft revision.
- Written contracts and durable handoffs define this skill's boundary; Markdown cannot enforce external locks or atomic commits.
