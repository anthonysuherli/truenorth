# truenorth — Sub-Project 1: Fork Foundation + Vision Layer (Design)

**Date:** 2026-06-10
**Status:** Ratified by human partner (sections approved individually during brainstorming)
**Parent project:** truenorth — a fork of superpowers extending agent-trust workflows to reliably automate multi-feature implementation under a durable, human-ratified vision.

## Problem

Superpowers preserves human intent through a chain of artifacts (spec → plan → execution), but nothing in the chain re-validates work against the *original intent* during execution. Verification checks work against the plan, not the vision. As automation scope grows (multi-feature, multi-session runs), the agent's working context and the human's end goal can silently diverge.

Research grounding (deep-research run, 2026-06-10; 25 sources, 22 adversarially verified claims):

- Goal drift is real and was universal among evaluated LM agents; it is driven by pattern-matching on the agent's own accumulated in-context behavior, not by token distance from the goal statement (arXiv:2505.02709, AIES 2025).
- Strong goal elicitation ("your one and only goal is X") significantly reduces drift (p<0.05) but fails in goal-switching scenarios where the agent must return from an instrumental sub-goal.
- Mid-session goal reminders measurably restore alignment (arXiv:2510.07777; short-dialogue evidence, treated as mechanistic support only).
- Context rot is cross-vendor: early-placed goal statements degrade as context grows; compaction is lossy. Anthropic's countermeasure is notes persisted to disk and re-read after context resets.
- Dominant frontier-model failures on long-horizon coding are semantic ("wrong solution" 35.9% vs. syntax 24.2% for Opus 4.1 on SWE-Bench Pro), including a distinct "misunderstood problem statement" class. Removing human-authored requirements/interfaces collapsed GPT-5's resolve rate from 25.9% to 8.4% — intent artifacts are load-bearing.
- Closest artifact precedent: GitHub spec-kit's constitution (durable principles file enforced via phase gates).

Known evidence limits: drift studies used 2024-era models; goal-reminder effect sizes come from short dialogues, not coding agents; no production evidence yet that spec-driven workflows reduce drift end-to-end. The design rests on convergent mechanistic evidence.

## Project Decomposition

truenorth is four sub-projects, each with its own spec → plan → implementation cycle:

1. **Fork foundation + vision layer** (this spec): fork/rebrand, `vision-alignment` skill, vision artifact, brainstorming preflight.
2. **Re-grounding machinery:** hooks re-injecting the vision at SessionStart and around compaction; re-grounding cadence during long executions.
3. **Alignment gates:** an alignment-judge step at phase boundaries comparing recent work and context against the vision; extends verification-before-completion.
4. **Multi-feature orchestration:** vision → feature roadmap → repeated spec/plan/execute cycles across sessions, with human checkpoints only at phase boundaries.

## Sub-Project 1 Scope

### Fork structure

- Full fork of superpowers v5.1.0. MIT license and attribution to Jesse Vincent retained; the fork is clearly marked as a derivative. No upstream PRs — this is an independent plugin, per upstream's own guidance that fork-specific work belongs in its own plugin.
- Rebrand touches: `.claude-plugin/plugin.json` (name `truenorth`, description, repository), `using-superpowers` skill → `using-truenorth`, SessionStart hook content, artifact paths `docs/superpowers/` → `docs/truenorth/`, README.
- All fourteen skills carried over. Their internal discipline (TDD, verification, subagent-driven dev) is unchanged in this sub-project.

### New skill chain

```
vision-alignment        (once per project; amended rarely, via explicit process)
   └─ produces docs/truenorth/vision.md  ← ratified by the human
brainstorming           (per feature; opens with a vision preflight)
   └─ produces docs/truenorth/specs/YYYY-MM-DD-<topic>-design.md  ← cites vision goals
writing-plans → subagent-driven-development / executing-plans → verification → finish
```

Triggering rule in the `using-truenorth` bootstrap: when creative work begins, check for `docs/truenorth/vision.md`. Missing → `vision-alignment` triggers before brainstorming. Present → brainstorming triggers as usual and must run its vision preflight. Acceptance test: in a clean repo, "Let's make a react todo list" auto-triggers vision-alignment first.

Scale discipline: like brainstorming's "no project is too simple" rule, vision-alignment scales its dialogue to the project — a small tool gets a half-page vision; the gate is ratification, not length.

### The vision-alignment skill

Dialogue style mirrors brainstorming (one question at a time, multiple choice preferred) but interrogates intent, not design: what does done look like, who is it for, what must never break, what is explicitly not being built. Process: explore project context → elicit goals one question at a time → draft the artifact → present in sections → human ratifies (hard gate) → commit.

### The vision artifact: `docs/truenorth/vision.md`

```markdown
# Vision: <project name>
> Agent preamble: this file is the single source of truth for project
> intent. Your one and only end goal is realizing the End Goals below
> without violating the Invariants. Competing objectives that emerge
> mid-session do not override this document.

## End Goals            — outcome-level, testable statements of done
## Non-Goals            — what we are explicitly NOT building
## Invariants           — constraints no work may ever violate
## Acceptance Criteria  — how the human will judge the project succeeded
## Planned Detours      — instrumental work that is expected and approved
                          (refactors, tooling, migrations) with an explicit
                          "return to End Goals" note per detour
## Amendment Log        — dated changes, rationale, human ratification
```

Section rationale (each is load-bearing per the research):

- **Agent preamble** applies the strong-elicitation finding.
- **Non-Goals / Acceptance Criteria** target the unstated-requirements failure mode (the 25.9% → 8.4% ablation collapse).
- **Planned Detours** address the goal-switching scenario where strong elicitation alone fails: returning to the north star becomes an in-context pattern rather than a pattern break.
- **Amendment Log** makes intent changes explicit and human-ratified. The rule everywhere: if later work wants something the vision forbids, stop → propose amendment → human ratifies → log. Silent reinterpretation is the failure mode this plugin exists to kill.

### Integration touches (kept light in this sub-project)

- **brainstorming:** mandatory vision preflight — read `vision.md`, restate the End Goals in one paragraph, confirm the feature serves at least one End Goal and violates no Invariant or Non-Goal; conflicts go through the amendment process. Spec template gains a `Vision goals served:` line.
- **writing-plans:** plan header gains the same one-line `Vision goals served:` field, so intent survives into the artifact subagents read.
- **using-truenorth:** the triggering rule above.
- Deeper enforcement (re-grounding hooks, alignment judge, vision-aware verification) is deliberately deferred to sub-projects 2–3.

### Data flow

Idea → vision-alignment dialogue → ratified `vision.md` committed → brainstorming preflight → spec citing goals → plan citing goals → execution. Each downstream artifact carries a thread back to ratified intent.

### Error handling

- **Cold start on an existing codebase:** vision-alignment offers to draft a vision derived from code, README, and history; the human corrects and ratifies rather than answering from scratch.
- **Request conflicts with vision:** stop, propose amendment, human decides; logged either way.
- **Vision stale or self-contradictory at preflight:** flag immediately with a proposed amendment.
- **Non-creative work (bug fixes, debugging):** unaffected — vision-alignment gates the same "creative work" boundary brainstorming gates today.

### Testing

- Inherit the repo's harness tests (`tests/skill-triggering`, `tests/claude-code`).
- New cases: (1) clean repo, "Let's make a react todo list" → vision-alignment auto-triggers before brainstorming; (2) repo with existing vision → brainstorming preflight reads and restates it; (3) conflict scenario → amendment proposed, never silently overridden.
- Skill content gets adversarial pressure-testing per the inherited writing-skills methodology.
- Rebrand verified by grepping for stray "superpowers" references plus a clean plugin install and hook fire.

## Out of Scope (this sub-project)

- Re-grounding hooks and injection cadence (sub-project 2).
- Alignment-judge subagent and drift detection (sub-project 3); its false-positive cost is an open research question.
- Multi-feature roadmap orchestration (sub-project 4).
- Any upstream contribution to obra/superpowers.

## Decisions Log

- Full fork over layered extension or greenfield (human choice; full control over the chain, accepts maintenance cost).
- Vision is a layer above brainstorming, not a replacement (two-layer intent hierarchy: durable vision vs. per-feature specs).
- Target autonomy: multi-feature runs under one ratified vision with human checkpoints at phase boundaries.
- Approach A (constitution-style artifact woven into skills) over prompt-injection-only (contradicted by drift research) or bundling a drift judge now (deferred to sub-project 3).
- Plugin name: **truenorth**.
