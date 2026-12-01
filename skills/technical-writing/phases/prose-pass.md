# Gate: Humanizer Audit and Eng-to-Eng Wording Pass

## Entry Guard

Selected by `phases/router.md` when `strip-machinery` has a fresh `completed` or valid `skipped` handoff for the current draft hash and `prose-pass` has no fresh `completed` handoff for that hash.

## Inputs

- Target draft on disk
- `contract` handoff (`register` setting) in `<target-dir>/WRITING-HANDOFF.md`
- Companion skill `$human-writing`

## Bounded Work and Delegation

Run two sequential sub-passes inside this gate, then run the deterministic tell check last (conversational rewrites re-introduce filler words if checked earlier):

### Sub-pass A: Semantic progression and mechanical tell audit

1. **Delegate semantic and cohesion audits to `$human-writing`:** Run its necessity audit (Deletion, Link, Referent, Demonstration, Substitution) and remove repeated antithesis or epanorthosis structures.
2. **Scrub mechanical tells paragraph by paragraph:**
   - Replace em dashes, en dashes, and curly quotes with periods, commas, colons, parentheses, and straight quotes.
   - Remove decorative bolding in prose and `**Label:**` bullet lists; keep plain text and inline code for filenames and wire tokens.
   - Convert passive clauses and misattributed subjects (`"incoming messages are judged"`, `"the Ledger marks"`) into active actors (`"order incoming messages"`, `"the Orchestrator marks"`).
   - Use plain verbs (`is`, `are`, `has`, `runs`, `waits`, `breaks`) in place of `serves as`, `operates as`, `functions as`, `acts as`, `boasts`, `features`, `offers`.
   - Cut staged run-ups (`"There is one catch..."`, `"Here's what that looks like in practice."`), one-line recap closers, forced triads, shallow `-ing` tails, and `rather than` / `instead of` rhythm crutches.

### Sub-pass B: Eng-to-eng peer wording pass

Run when `register` is `eng-to-eng` (the default for engineering articles and tutorials; skip only when `contract` explicitly set `register: formal`):

1. Use natural contractions (`you don't`, `it's`, `can't`, `hasn't`) and direct peer address.
2. Break dense multi-clause failure summaries into short, distinct sentences so each failure lands on its own beat.
3. Replace stiff documentationese with spoken engineering phrasing while preserving exact technical precision:
   - `splits work across` -> `comes down to`
   - `durable branch lifecycle` -> `own a long-running branch`
   - `gives you idempotence out of a Markdown file` -> `duplicate messages become a no-op`
   - `throw away the entire chat transcript` -> `nuke the whole chat transcript`
   - `ambiguous cases count as gated` -> `when in doubt, it waits`
   - `serializes deploys to the same target` -> `deploys to the same target run one at a time`
   - `uses more tokens` -> `burns more tokens`
   - `open a subagent thread to steer a complex scope` -> `jump into a subagent thread to steer a messy change`

### Deterministic Tell Verification (run after Sub-pass B)

Run a regex search on the target draft for:

```text
—|–| -- |“|”|’|\*\*|crucial|pivotal|robust|landscape|interplay|intricate|underscore|highlight|showcase|delve|enhance|align with|meticulous|quietly|enduring|valuable|actually|basically|serves as|operates as|functions as|acts as|boasts|features|offers|rather than|instead of|unlock|invariants|dimensions
```

Require **0 matches** (or explicitly log any verbatim quoted-source exception in `Validation`).

## Invariants

- Zero technical distinctions or verified facts are altered while tightening wording.
- `$human-writing` necessity checks hold after the eng-to-eng rewrite.
- The post-rewrite tell check returns 0 unexcused matches.

## Completion Evidence

- `$human-writing` audit passed.
- Sub-pass B applied (or skipped per explicit `register: formal`).
- Exact post-rewrite tell-grep match count (`0`) and updated draft hash recorded in `Validation`.

## Declared Exits

- `completed`: prose audit, peer wording pass, and 0-hit tell check passed on the current draft revision.
- `blocked`: prose edit exposed a broken causal link or inaccurate claim that requires technical rework in `draft`.
- `human_steering_required`: target register conflicts with explicit author style preferences; record conflict and required decision.

## Durable Handoff and Re-entry

Commit the `Phase: prose-pass` block to `<target-dir>/WRITING-HANDOFF.md` with `<input_hash> -> <output_hash>` in `Resume identity`. If the rewrite introduced a new role or runtime claim, record `Editorial state: re-verify strip-machinery` so the router re-runs `strip-machinery.md`. Stop on `blocked` or `human_steering_required`; otherwise stop or re-enter `SKILL.md` root router.
