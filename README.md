> Built on [superpowers](https://github.com/obra/superpowers) by [Jesse Vincent](https://github.com/obra) — the agentic dev methodology that actually works. MIT licensed.

# truenorth

truenorth is a software development methodology plugin for coding agents, forked from [superpowers](https://github.com/obra/superpowers) by Jesse Vincent (MIT). It extends the superpowers skill chain to support reliably automated multi-feature implementation under a durable, human-ratified project vision.

## What it adds

**superpowers** gives agents a full dev methodology: spec → plan → TDD execution with subagents, verification, and code review. Agents can run autonomously for hours on a single feature.

**truenorth** adds the missing layer: before any feature design begins, a `vision-alignment` skill establishes a ratified intent artifact (`docs/truenorth/vision.md`) — end goals, non-goals, invariants, acceptance criteria, and planned detours. Every downstream spec and plan cites the vision goals it serves. This targets the dominant failure mode in long-horizon agentic coding: the agent coherently pursues the *wrong* goal.

The evidence base: goal drift is universal among evaluated LM agents and is driven by pattern-matching on in-context behavior, not token distance from the original goal. Removing human-authored requirements and interface specs from coding-agent tasks collapsed resolve rates from 25.9% to 8.4% in SWE-Bench Pro ablations. Intent artifacts are load-bearing, not documentation. (See `docs/truenorth/specs/2026-06-10-truenorth-vision-alignment-design.md` for the full research citations.)

## How it works

1. **Vision alignment (once per project):** the `vision-alignment` skill elicits your end goals through a focused dialogue, drafts `docs/truenorth/vision.md`, and asks you to ratify it before any feature work begins.
2. **Brainstorming (per feature):** opens with a mandatory vision preflight — reads the vision, confirms the feature serves it, and surfaces conflicts before design begins.
3. **Plans:** every plan header includes a `Vision goals served:` field so the artifact subagents execute against is grounded in ratified intent.
4. **Everything else:** TDD, subagent-driven development, verification, code review, and the other 11 skills from superpowers are carried over unchanged.

## Credits

truenorth is a fork of [superpowers v5.1.0](https://github.com/obra/superpowers) by Jesse Vincent, licensed MIT. Changes and extensions by Anthony Suherli.

## Installation

### Claude Code

```bash
/plugin install truenorth@<registry-url>
```

Or install locally by cloning this repo and pointing your plugin directory at it.

## Sub-projects

This fork is developed in four phases, each with its own spec:

1. **Fork foundation + vision layer** (current) — rebrand, vision-alignment skill, vision artifact, brainstorming preflight.
2. **Re-grounding machinery** — hooks that re-inject the vision at SessionStart and around compaction.
3. **Alignment gates** — alignment-judge subagent at phase boundaries; detects goal drift before it compounds.
4. **Multi-feature orchestration** — vision → roadmap → repeated spec/plan/execute cycles across sessions.
