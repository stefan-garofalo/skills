# skills

Shareable skills for governed agent workflows and general-purpose prose.

This repo contains six skills:

- `domain-plan`
- `domain-execute`
- `human-writing`
- `orchestrator`
- `technical-writing`
- `write-graph-based-skills`

It also includes one optional Codex role file:

- `extras/sparky.toml`

## What this workflow is

This skillset is built around one idea:

1. Take one broader story or domain task.
2. Decompose it into explicit child tasks with dependencies.
3. Persist that structure into a backlog and a `*-plan.md` artifact.
4. Execute only unblocked tasks in parallel.
5. Validate each task through explicit completion criteria.

In other words, this repo is not just "two prompts".
It is a small operating model for swarm-style execution.

## What each skill does

### `domain-plan`

Purpose:

- take a broader story/domain task
- research current codebase and dependencies
- invoke a dependency-aware planner
- normalize the result into an execution-ready `*-plan.md`
- add task metadata needed by workers
- sync child tasks into a backlog

Important outputs:

- explicit task IDs
- `depends_on`
- `location`
- `validation`
- `tdd_target`
- `review_mode`
- backlog item references

Practical meaning:
`domain-plan` turns a high-level story into a durable execution contract.

### `domain-execute`

Purpose:

- read an approved `*-plan.md`
- treat that plan as the source of truth
- sync exact worker briefs back into the backlog
- choose the execution path
- run dependency-aware waves of workers
- enforce TDD-first and validation rules
- keep plan and backlog state updated during execution

Practical meaning:
`domain-execute` turns the plan contract into governed swarm execution.

### `human-writing`

Purpose:

- draft and revise human-facing prose through semantic progression
- make every sentence change understanding, expectation, emotion, or action
- preserve coherent logical and narrative links
- control repeated antithesis, epanorthosis, and synthetic writing tics
- validate paragraphs through deletion, link, and substitution tests

Practical meaning:
`human-writing` produces coherent, high-signal prose across subjects, genres, and formats.

### `orchestrator`

Purpose:

- run one long-lived AFK Orchestrator thread for large work across several repos that depend on each other
- split the work into one Track thread per scope, and use short-lived Workers for checks and waits
- keep run state in two files on disk: `charter.md` (rules, merge style, deploy targets, human gates) and `ledger.md` (Tracks, Needs-you items, decisions, events)
- merge only the commit a Track reports as `ready <PR> @ <commit>`, then deploy, verify live, and settle each Track
- report in three parts (Needs you, Changed since last report, Running) and hold only the work behind a human gate
- bind to any host that can spawn a thread in another repo and message between threads

Practical meaning:
`orchestrator` turns several coupled coding threads into one resumable run that you check in on, without becoming the message router yourself.

### `technical-writing`

Purpose:

- run technical articles and tutorials through a Durable Workflow Graph (`contract` -> `draft` -> `strip-machinery` -> `prose-pass` -> `verify`)
- define a reader contract (`reader + gap + claim + evidence + payoff`) and verify external claims against primary sources
- delegate raw material, spine, and structure to `$writing-fragments`, `$writing-beats`, and `$writing-shape`, and prose progression to `$human-writing`
- enforce theory discipline (strip leaked internal skill modes, assumed runtime machinery, and private setup mechanics)
- run paragraph-level tell checks, eng-to-eng peer wording passes, and repo build verification before declaring `publication_ready`

Practical meaning:
`technical-writing` turns a technical claim into a publication-ready article through resumable, evidence-gated phases.

### `write-graph-based-skills`

Purpose:

- make a Durable Workflow Graph the default architecture for multi-step skills
- define explicit topology, state guards, and actor-like gate boundaries
- persist phase-scoped handoffs that support cold resume and repair cycles
- keep suggested routes advisory while terminal guards control completion
- generate progressively disclosed skill packages with one router and bounded gate files

Practical meaning:
`write-graph-based-skills` turns a multi-step skill into a guarded, resumable workflow whose final state accounts for every mandatory obligation.

### `extras/sparky.toml`

Purpose:

- optional worker role for Spark-based execution
- used only when you want `spark` mode together with `$parallel-task-spark`

Practical meaning:
this file is not part of the generic workflow.
It is a Codex-specific runtime convenience.

## Agnostic vs Codex-specific

### Workflow concepts that are agnostic

These parts are portable to other agent systems:

- one parent story becomes multiple child tasks
- child tasks have explicit dependencies
- plan artifact is the execution contract
- backlog is the external source of truth
- execution proceeds in waves
- workers get bounded ownership
- validation is explicit, not inferred
- TDD target is defined before execution
- browser/runtime validation can be required per task

If you use another harness, these ideas still apply.

### Runtime dependencies for planning and execution

The planning and execution skills rely on a larger environment:

- a dependency-aware planner skill
- a dependency-aware parallel executor skill
- a TDD-oriented execution discipline
- a browser/runtime validation capability
- a backlog tool or CLI
- git-aware repo context

In this repo, those dependencies are documented but not bundled.

## Skill dependencies

`human-writing`, `orchestrator`, and `write-graph-based-skills` are standalone. `orchestrator` needs a host with cross-thread messaging (see `skills/orchestrator/references/hosts.md`). `technical-writing` composes the bundled `human-writing` skill. `domain-plan` and `domain-execute` rely on companion skills and tools.

### `technical-writing`

Required companion skill:

- `$human-writing` (bundled in this repo)

Optional upstream companion skills (delegated when drafting from scratch):

- `$writing-fragments`
- `$writing-beats`
- `$writing-shape`

### `domain-plan`

Expected companion skills:

- `$swarm-planner`
- `$tdd`

Direct runtime expectation:

- `opensrc` for source-aware dependency research

### `domain-execute`

Expected companion skills:

- `$parallel-task`
- `$parallel-task-spark`
- `$tdd`
- `Agent Browser`

Direct runtime expectations:

- `agent-browser` when `review_mode` is `browser` or `mixed`
- `portless` when worktree-based server validation is needed

### Workflow dependency between the two

- `domain-execute` assumes a `*-plan.md` produced in the `domain-plan` shape
- `spark` mode additionally assumes the optional `sparky` role is installed and registered

Without these skill dependencies, the two skills are incomplete.

## Tool dependencies

These are external tools or binaries, not skills.

| Tool | Used by | Required | Why it exists | Link |
|------|---------|----------|---------------|------|
| `opensrc` | `domain-plan` | Yes | Reads package/repo source context before planning | https://github.com/vercel-labs/opensrc |
| `agent-browser` | `domain-execute` | Yes for browser review modes | Validates runtime/browser behavior | https://github.com/vercel-labs/agent-browser |
| `portless` | `domain-execute` | Optional | Avoids local port conflicts across worktrees | https://github.com/vercel-labs/portless |

## Other environment dependencies

Required or strongly expected:

- a backlog CLI or equivalent workflow
- git

Usually useful:

- GitHub CLI if you want repo-native finalize steps

Optional:

- repo-native hosting CLI if you want finalize/push/review automation

## Install

### Install with the `skills` CLI

The `skills.sh` / Vercel skills CLI installs skills from a GitHub repository:

```bash
npx skills add stefan-garofalo/skills
```

Useful variants:

```bash
# List the skills in this repo without installing
npx skills add stefan-garofalo/skills --list

# Install all skills from this repo
npx skills add stefan-garofalo/skills --skill '*'

# Install globally for supported agents
npx skills add stefan-garofalo/skills -g --skill '*'

# Install the Durable Workflow Graph authoring skill globally for Codex and Claude Code
npx skills add stefan-garofalo/skills -g -a codex -a claude-code --skill write-graph-based-skills -y
```

Important:

- installing `stefan-garofalo/skills` installs the skills contained in this repo
- it does **not** automatically install companion skills from other repos just because they are mentioned in this README
- this repo currently bundles only:
  - `domain-plan`
  - `domain-execute`
  - `human-writing`
  - `orchestrator`
  - `technical-writing`
  - `write-graph-based-skills`
- companion skills such as `$swarm-planner`, `$parallel-task`, `$parallel-task-spark`, `$tdd`, and `Agent Browser` must already exist in the host environment or be installed separately

If you want a true one-command install experience for all companion skills, they must be bundled into the same repo or published in another repo with its own explicit install command.

### Copy-paste install block for the current dependency set

If you want the currently documented skill set in one pass, install these skills explicitly:

```bash
# This repo
npx skills add stefan-garofalo/skills --skill domain-plan
npx skills add stefan-garofalo/skills --skill domain-execute
npx skills add stefan-garofalo/skills --skill human-writing
npx skills add stefan-garofalo/skills --skill orchestrator
npx skills add stefan-garofalo/skills --skill technical-writing
npx skills add stefan-garofalo/skills --skill write-graph-based-skills

# Planner / executor dependencies
npx skills add am-will/swarms --skill swarm-planner
npx skills add am-will/swarms --skill parallel-task
npx skills add am-will/swarms --skill parallel-task-spark

# TDD dependency
npx skills add mattpocock/skills --skill tdd

# Browser validation dependency
npx skills add vercel-labs/agent-browser --skill agent-browser
```

Notes:

- this is explicit installation, not transitive dependency resolution
- `spark` execution also requires the optional `sparky` role from `extras/sparky.toml` if your host supports Codex-style roles
- `agent-browser` here is the skill package; the `agent-browser` binary itself is still a separate tool dependency documented below

### Optional Codex `spark` setup

If you are using Codex and want `spark` mode, also install the optional role file:

```bash
mkdir -p ~/.codex/agents
cp extras/sparky.toml ~/.codex/agents/
```

Then register it in `~/.codex/config.toml`:

```toml
[agents.sparky]
description = "Fast implementation worker for swarm execution"
config_file = "/ABSOLUTE/PATH/TO/.codex/agents/sparky.toml"
```

## Typical usage

Planning:

```text
Use $domain-plan to create an execution-ready domain plan and sync tasks to the chosen backlog.
```

Execution:

```text
Use $domain-execute to run an approved domain plan with the selected swarm executor.
```

Human writing:

```text
Use $human-writing to draft or revise this prose with semantic progression and natural rhythm.
```

Orchestration:

```text
Use $orchestrator to run this cross-repo feature with one Track per repo.
```

Technical writing:

```text
Use $technical-writing to produce a publication-ready technical explanation.
```

## What you will likely customize

Most adopters will need to adapt:

- backlog-specific instructions
- finalize/push/review behavior
- worker role configuration
- browser/runtime validation expectations
- host-specific repo tooling

The core reusable pieces are:

- plan-first execution
- explicit dependency graph
- backlog as source of truth
- bounded task handoff
- validation-first completion rules

## Repository contents

```text
skills/
  domain-plan/
    SKILL.md
    agents/openai.yaml
  domain-execute/
    SKILL.md
    agents/openai.yaml
  human-writing/
    SKILL.md
    agents/openai.yaml
  orchestrator/
    SKILL.md
    AUTHORING-HANDOFF.md
    agents/openai.yaml
    gates/
      router.md
      intake.md
      charter.md
      spawn.md
      listen.md
      merge.md
      ship.md
      verify.md
      settle.md
    references/
      charter.md
      hosts.md
      ledger.md
      report.md
      track-brief.md
  technical-writing/
    SKILL.md
    AUTHORING-HANDOFF.md
    agents/openai.yaml
    phases/
      router.md
      contract.md
      draft.md
      strip-machinery.md
      prose-pass.md
      verify.md
    references/
      invariants.md
extras/
  sparky.toml
```

## Notes

- The prompt logic tries to stay host-agnostic where possible by deriving repo host context from git remotes.
- `spark` mode is optional and Codex-specific.
- The workflow is broader than Codex; only the `sparky` role setup is Codex-specific here.
- `agents/openai.yaml` intentionally stays minimal. The current `skill-creator` reference documents `dependencies.tools` only for MCP entries, so binary dependencies such as `opensrc`, `agent-browser`, and `portless` are documented here in the README instead of being forced into `openai.yaml`.
- Current `skills.sh` docs describe repo installation and per-repo skill selection, but do not document transitive dependency installation across repos. This README therefore assumes companion skills are installed separately unless they are bundled in the same repository.
