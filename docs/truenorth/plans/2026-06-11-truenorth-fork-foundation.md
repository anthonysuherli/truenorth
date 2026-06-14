# truenorth Fork Foundation + Vision Layer Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use truenorth:subagent-driven-development (recommended) or truenorth:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fork superpowers v5.1.0 into an independent plugin named `truenorth`, add the `vision-alignment` skill and `docs/truenorth/vision.md` artifact, wire the triggering logic in the bootstrap, and integrate vision preflight into brainstorming and writing-plans.

**Architecture:** Full fork of the superpowers repo; all 14 existing skills are carried over unchanged except brainstorming (vision preflight added) and writing-plans (`Vision goals served:` field added). A new `vision-alignment` skill is created. The `using-superpowers` skill is renamed `using-truenorth` and gains the vision-gate triggering rule. The session-start hook is updated to inject the renamed bootstrap. All `superpowers:` cross-references and `docs/superpowers/` paths are updated throughout.

**Vision goals served:** Establish durable human-ratified project intent (truenorth sub-project 1, spec at `docs/superpowers/specs/2026-06-10-truenorth-vision-alignment-design.md`).

**Tech Stack:** Bash (hooks), Markdown (skills/README), JSON (plugin manifests).

---

## File Map

**Create:**
- `skills/vision-alignment/SKILL.md` — new vision-alignment skill

**Rename (git mv):**
- `skills/using-superpowers/` → `skills/using-truenorth/`

**Modify:**
- `.claude-plugin/plugin.json` — name, description, homepage, repository
- `package.json` — name field
- `hooks/session-start` — using-superpowers → using-truenorth path; session context string; legacy skills warning path
- `skills/using-truenorth/SKILL.md` — name frontmatter; add vision-gate section; superpowers: → truenorth: refs
- `skills/using-truenorth/references/gemini-tools.md` — superpowers: → truenorth:
- `skills/brainstorming/SKILL.md` — add vision preflight step 0; add `Vision goals served:` to spec template; `docs/superpowers/` → `docs/truenorth/`
- `skills/brainstorming/spec-document-reviewer-prompt.md` — `docs/superpowers/` → `docs/truenorth/`
- `skills/brainstorming/visual-companion.md` — `.superpowers/` → `.truenorth/`
- `skills/brainstorming/scripts/start-server.sh` — `.superpowers/brainstorm` → `.truenorth/brainstorm`
- `skills/brainstorming/scripts/stop-server.sh` — `.superpowers/` comment → `.truenorth/`
- `skills/brainstorming/scripts/frame-template.html` — Superpowers branding → truenorth
- `skills/writing-plans/SKILL.md` — plan header: add `Vision goals served:` field; `docs/superpowers/` → `docs/truenorth/`; `superpowers:` → `truenorth:`
- `skills/executing-plans/SKILL.md` — `superpowers:` → `truenorth:`
- `skills/subagent-driven-development/SKILL.md` — `superpowers:` → `truenorth:`; `docs/superpowers/` → `docs/truenorth/`; `~/.config/superpowers/` → `~/.config/truenorth/`
- `skills/systematic-debugging/SKILL.md` — `superpowers:` → `truenorth:`
- `skills/writing-skills/SKILL.md` — `superpowers:` → `truenorth:`
- `skills/writing-skills/testing-skills-with-subagents.md` — `superpowers:` → `truenorth:`
- `skills/requesting-code-review/SKILL.md` — `docs/superpowers/` → `docs/truenorth/`
- `skills/using-git-worktrees/SKILL.md` — `~/.config/superpowers/` → `~/.config/truenorth/`
- `skills/finishing-a-development-branch/SKILL.md` — `~/.config/superpowers/` → `~/.config/truenorth/`
- `README.md` — rebrand to truenorth

**New test file:**
- `tests/skill-triggering/prompts/vision-alignment.txt`

---

### Task 1: Rebrand plugin manifest and package.json

**Files:**
- Modify: `.claude-plugin/plugin.json`
- Modify: `package.json`

- [ ] **Step 1: Write the verification command (run before any changes — expect it to fail)**

```bash
grep -q '"name": "truenorth"' .claude-plugin/plugin.json && echo PASS || echo FAIL
```

Expected output: `FAIL`

- [ ] **Step 2: Update `.claude-plugin/plugin.json`**

Replace the entire file with:

```json
{
  "name": "truenorth",
  "description": "truenorth — extended software development methodology for coding agents: vision alignment, TDD, debugging, and proven techniques for reliably automating multi-feature implementations",
  "version": "1.0.0",
  "author": {
    "name": "Anthony Suherli"
  },
  "homepage": "https://github.com/anthonysuherli/truenorth",
  "repository": "https://github.com/anthonysuherli/truenorth",
  "license": "MIT",
  "keywords": [
    "skills",
    "vision-alignment",
    "tdd",
    "debugging",
    "collaboration",
    "best-practices",
    "workflows"
  ]
}
```

Note: bump version to 1.0.0 — this is a new plugin, not a patch to superpowers.

- [ ] **Step 3: Update `package.json` name field**

Edit `package.json` — change `"name": "superpowers"` to `"name": "truenorth"`.

- [ ] **Step 4: Re-run the verification command — expect PASS**

```bash
grep -q '"name": "truenorth"' .claude-plugin/plugin.json && echo PASS || echo FAIL
grep -q '"name": "truenorth"' package.json && echo PASS || echo FAIL
```

Expected: both `PASS`

- [ ] **Step 5: Commit**

```bash
git add .claude-plugin/plugin.json package.json
git commit -m "rebrand: rename plugin from superpowers to truenorth v1.0.0"
```

---

### Task 2: Rename using-superpowers skill directory to using-truenorth

**Files:**
- Rename: `skills/using-superpowers/` → `skills/using-truenorth/`
- Modify: `skills/using-truenorth/SKILL.md` (frontmatter + vision-gate + cross-refs)
- Modify: `skills/using-truenorth/references/gemini-tools.md` (cross-refs)

- [ ] **Step 1: Write the verification command (run before changes — expect FAIL)**

```bash
ls skills/using-truenorth/SKILL.md 2>/dev/null && echo PASS || echo FAIL
```

Expected: `FAIL`

- [ ] **Step 2: Rename the directory with git mv**

```bash
git mv skills/using-superpowers skills/using-truenorth
```

- [ ] **Step 3: Update the frontmatter `name:` in `skills/using-truenorth/SKILL.md`**

Find and replace in the file header only:

```
name: using-superpowers
```

→

```
name: using-truenorth
```

- [ ] **Step 4: Add the vision-gate section to `skills/using-truenorth/SKILL.md`**

In the `## Skill Priority` section, BEFORE the numbered list (after "When multiple skills could apply, use this order:"), add:

```markdown
## Vision Gate

Before any creative work begins, check for `docs/truenorth/vision.md`:
- **File missing:** invoke `truenorth:vision-alignment` BEFORE brainstorming. Do not proceed to brainstorming until vision-alignment completes and the human ratifies the vision.
- **File present:** invoke `truenorth:brainstorming` as usual; the preflight at the start of brainstorming reads the vision and confirms alignment.

This check takes precedence over the normal skill priority order below. It applies to the same "creative work" boundary that brainstorming gates: building features, adding functionality, modifying behavior. It does NOT apply to debugging, code review, or other non-creative tasks.

```

- [ ] **Step 5: Update all `superpowers:` references in `skills/using-truenorth/SKILL.md`**

Using replace_all: `superpowers:` → `truenorth:` throughout the entire file.

Verify:

```bash
grep -c "superpowers:" skills/using-truenorth/SKILL.md && echo "(should be 0)"
```

Expected: `0`

- [ ] **Step 6: Update `skills/using-truenorth/references/gemini-tools.md`**

Using replace_all: `superpowers:` → `truenorth:` throughout the file.

Verify:

```bash
grep -c "superpowers:" skills/using-truenorth/references/gemini-tools.md && echo "(should be 0)"
```

Expected: `0`

- [ ] **Step 7: Re-run the verification command — expect PASS**

```bash
ls skills/using-truenorth/SKILL.md && echo PASS
grep -q "name: using-truenorth" skills/using-truenorth/SKILL.md && echo "name PASS"
grep -q "docs/truenorth/vision.md" skills/using-truenorth/SKILL.md && echo "vision-gate PASS"
ls skills/using-superpowers/ 2>/dev/null && echo "OLD DIR STILL EXISTS (FAIL)" || echo "old dir gone PASS"
```

Expected: three `PASS` lines, then `old dir gone PASS`

- [ ] **Step 8: Commit**

```bash
git add skills/using-truenorth/ skills/using-superpowers/
git commit -m "rebrand: rename using-superpowers → using-truenorth, add vision-gate triggering rule"
```

---

### Task 3: Update session-start hook

**Files:**
- Modify: `hooks/session-start`

The hook has three strings to update:
1. The `SKILL.md` path it reads: `skills/using-superpowers/SKILL.md` → `skills/using-truenorth/SKILL.md`
2. The `session_context` variable string: `"superpowers"` → `"truenorth"` (in two places: "You have superpowers." and `using-superpowers` skill name)
3. The legacy skills warning path: `~/.config/superpowers/skills` → `~/.config/truenorth/skills`

- [ ] **Step 1: Write the verification command (expect FAIL before changes)**

```bash
grep -q "using-truenorth" hooks/session-start && echo PASS || echo FAIL
```

Expected: `FAIL`

- [ ] **Step 2: Update the SKILL.md path in `hooks/session-start`**

Find:

```bash
using_superpowers_content=$(cat "${PLUGIN_ROOT}/skills/using-superpowers/SKILL.md" 2>&1 || echo "Error reading using-superpowers skill")
```

Replace with:

```bash
using_superpowers_content=$(cat "${PLUGIN_ROOT}/skills/using-truenorth/SKILL.md" 2>&1 || echo "Error reading using-truenorth skill")
```

- [ ] **Step 3: Update the session context strings in `hooks/session-start`**

Find:

```bash
session_context="<EXTREMELY_IMPORTANT>\nYou have superpowers.\n\n**Below is the full content of your 'superpowers:using-superpowers' skill - your introduction to using skills. For all other skills, use the 'Skill' tool:**\n\n${using_superpowers_escaped}\n\n${warning_escaped}\n</EXTREMELY_IMPORTANT>"
```

Replace with:

```bash
session_context="<EXTREMELY_IMPORTANT>\nYou have truenorth.\n\n**Below is the full content of your 'truenorth:using-truenorth' skill - your introduction to using skills. For all other skills, use the 'Skill' tool:**\n\n${using_superpowers_escaped}\n\n${warning_escaped}\n</EXTREMELY_IMPORTANT>"
```

- [ ] **Step 4: Update the legacy skills warning path in `hooks/session-start`**

Find:

```bash
legacy_skills_dir="${HOME}/.config/superpowers/skills"
```

Replace with:

```bash
legacy_skills_dir="${HOME}/.config/truenorth/skills"
```

Update the warning message text accordingly:

Find:

```bash
    warning_message="\n\n<important-reminder>IN YOUR FIRST REPLY AFTER SEEING THIS MESSAGE YOU MUST TELL THE USER:⚠️ **WARNING:** Superpowers now uses Claude Code's skills system. Custom skills in ~/.config/superpowers/skills will not be read. Move custom skills to ~/.claude/skills instead. To make this message go away, remove ~/.config/superpowers/skills</important-reminder>"
```

Replace with:

```bash
    warning_message="\n\n<important-reminder>IN YOUR FIRST REPLY AFTER SEEING THIS MESSAGE YOU MUST TELL THE USER:⚠️ **WARNING:** truenorth now uses Claude Code's skills system. Custom skills in ~/.config/truenorth/skills will not be read. Move custom skills to ~/.claude/skills instead. To make this message go away, remove ~/.config/truenorth/skills</important-reminder>"
```

- [ ] **Step 5: Re-run the verification command — expect PASS**

```bash
grep -q "using-truenorth" hooks/session-start && echo PASS
grep -q "You have truenorth" hooks/session-start && echo context-PASS
grep -q "truenorth/skills" hooks/session-start && echo legacy-PASS
grep -c "superpowers" hooks/session-start && echo "(should be 0)"
```

Expected: three PASS lines, then `0`

- [ ] **Step 6: Smoke-test the hook runs without error**

```bash
CLAUDE_PLUGIN_ROOT="$(pwd)" bash hooks/session-start | python3 -m json.tool > /dev/null && echo "hook-syntax PASS"
```

Expected: `hook-syntax PASS`

- [ ] **Step 7: Commit**

```bash
git add hooks/session-start
git commit -m "rebrand: update session-start hook for truenorth bootstrap"
```

---

### Task 4: Create vision-alignment skill

**Files:**
- Create: `skills/vision-alignment/SKILL.md`

- [ ] **Step 1: Write the verification command (expect FAIL before creation)**

```bash
ls skills/vision-alignment/SKILL.md 2>/dev/null && echo PASS || echo FAIL
```

Expected: `FAIL`

- [ ] **Step 2: Create `skills/vision-alignment/SKILL.md`**

```bash
mkdir -p skills/vision-alignment
```

Write `skills/vision-alignment/SKILL.md` with the following exact content:

```markdown
---
name: vision-alignment
description: MUST run before brainstorming when docs/truenorth/vision.md does not exist. Also run when the user wants to review or amend the project vision. Establishes durable project intent — end goals, non-goals, invariants, acceptance criteria — ratified by the human before any feature design begins.
---

# Vision Alignment

Establish or amend the project's durable intent artifact — `docs/truenorth/vision.md` — before any creative feature work begins.

**Announce at start:** "I'm using the vision-alignment skill to establish the project vision."

## Hard Gate

<HARD-GATE>
Do NOT begin brainstorming, designing features, writing code, or taking any implementation action until:
1. `docs/truenorth/vision.md` exists AND
2. The human has explicitly ratified it in this session (new or confirmed current).
If vision.md exists from a prior session, read it, present a one-paragraph summary, and ask the human to confirm it is still current before proceeding. Do not assume it is current.
</HARD-GATE>

## Anti-Pattern: "This Project Is Too Small To Need A Vision"

Every creative project runs through this process. A weekend script, a single feature, a configuration tool — all of them. The vision can be a half-page for a small project; the gate is ratification, not length.

## Checklist

Complete in order. Create a task for each item.

1. **Announce** — state "I'm using the vision-alignment skill to establish the project vision."
2. **Check for existing vision** — does `docs/truenorth/vision.md` exist?
   - If yes: read it, present a one-paragraph summary, ask "Is this still current, or does it need updating?" If current: confirm and **exit** (hand off to brainstorming). If stale: jump to amendment flow (step 7).
   - If no: proceed to step 3.
3. **Explore project context** — read README, package.json or equivalent, key entry points, recent git log. Empty repo: skip.
4. **Cold-start offer** (existing codebase with code to read) — offer: "I've read the codebase. Want me to draft a starting vision you can correct, or start from scratch?"
5. **Elicit intent** — one question per message, multiple choice preferred. Cover all five:
   a. **End goals:** "What does done look like? What is the concrete outcome you are aiming for?"
   b. **Who it's for:** "Who uses this and what problem does it solve for them?"
   c. **Invariants:** "What must never break or be compromised, no matter what happens during implementation?"
   d. **Non-goals:** "What are you explicitly NOT building? What should this never become?"
   e. **Acceptance criteria:** "How will you know the project succeeded? What would you test, demo, or show to a stakeholder?"
   f. **Planned detours** (optional): "Are there any known refactors, migrations, or infrastructure tasks you expect to do before the main features? If so, what are they?"
6. **Draft vision artifact** — write `docs/truenorth/vision.md` using the template below, all sections filled from the elicitation dialogue.
7. **Present in sections** — show each section to the human, ask "Does this look right?" after each. Revise before moving on.
8. **Ratification hard gate** — ask explicitly: "Do you ratify this as the project vision?" Do NOT proceed to brainstorming until the human confirms.
9. **Commit** — `mkdir -p docs/truenorth && git add docs/truenorth/vision.md && git commit -m "vision: establish project vision"`
10. **Hand off** — announce "Vision ratified. Moving to brainstorming for feature design." then invoke truenorth:brainstorming.

## Vision Artifact Template

Write to `docs/truenorth/vision.md`. Create the directory if it does not exist (`mkdir -p docs/truenorth`).

```markdown
# Vision: <project name>
> Agent preamble: this file is the single source of truth for project
> intent. Your one and only end goal is realizing the End Goals below
> without violating the Invariants. Competing objectives that emerge
> mid-session do not override this document.

## End Goals
<!-- Outcome-level, testable statements of done. Start each with an action verb. -->

## Non-Goals
<!-- What we are explicitly NOT building. Be specific. -->

## Invariants
<!-- Constraints no work may ever violate, regardless of competing pressure or expediency. -->

## Acceptance Criteria
<!-- How the human will judge the project succeeded. Should be observable or testable. -->

## Planned Detours
<!-- Instrumental work that is expected and approved before or alongside the main features.
     Each entry ends with: "After this detour, return to [End Goal N]." -->

## Amendment Log
<!-- Format: YYYY-MM-DD — [what changed and why] — Ratified by: [human initials or session note] -->
```

**Scale to the project:** a small tool gets 3-5 bullets per section. A multi-month platform warrants a paragraph per section. The gate is ratification; the length is proportional to the scope.

## Amendment Process

When feature work reveals a conflict with the ratified vision:

1. **Stop.** Do not silently reinterpret the vision to fit the feature.
2. **State the conflict explicitly:** "Feature X requires Y, but the vision's Invariants say Z."
3. **Propose the amendment:** name the specific section and show the new text.
4. **Wait for human ratification.**
5. **If ratified:** edit `docs/truenorth/vision.md`, add an entry to the Amendment Log, commit.
6. **If declined:** re-scope the feature to fit the existing vision.

Silent reinterpretation is the exact failure mode this plugin exists to prevent.

## Error Paths

**Cold start on an existing codebase:** draft from code/README/git history; human corrects and ratifies rather than answering from scratch.

**Empty repo:** elicit from scratch; a one-sentence project description is enough to start the dialogue.

**Vision stale at preflight:** present the stale sections, propose updates, ratify before proceeding.

**Non-creative work (debugging, code review, refactoring within a ratified plan):** vision-alignment does not gate non-creative work. The triggering rule in `using-truenorth` only fires when starting creative feature work.
```

- [ ] **Step 3: Re-run the verification command — expect PASS**

```bash
ls skills/vision-alignment/SKILL.md && echo PASS
grep -q "name: vision-alignment" skills/vision-alignment/SKILL.md && echo frontmatter-PASS
grep -q "docs/truenorth/vision.md" skills/vision-alignment/SKILL.md && echo path-PASS
grep -q "HARD-GATE" skills/vision-alignment/SKILL.md && echo gate-PASS
grep -q "Amendment Log" skills/vision-alignment/SKILL.md && echo log-PASS
```

Expected: five PASS lines

- [ ] **Step 4: Commit**

```bash
git add skills/vision-alignment/SKILL.md
git commit -m "feat: add vision-alignment skill (truenorth sub-project 1)"
```

---

### Task 5: Add vision preflight to brainstorming skill

**Files:**
- Modify: `skills/brainstorming/SKILL.md`
- Modify: `skills/brainstorming/spec-document-reviewer-prompt.md`

- [ ] **Step 1: Write the verification command (expect FAIL before changes)**

```bash
grep -q "Vision Preflight" skills/brainstorming/SKILL.md && echo PASS || echo FAIL
```

Expected: `FAIL`

- [ ] **Step 2: Add Vision Preflight as step 0 in the Checklist section of `skills/brainstorming/SKILL.md`**

Find this line in the `## Checklist` section:

```
1. **Explore project context** — check files, docs, recent commits
```

Replace with:

```
0. **Vision preflight** — read `docs/truenorth/vision.md`; restate the End Goals in one paragraph; confirm the feature you are about to design serves at least one End Goal and violates no Invariant or Non-Goal. If a conflict exists, stop and invoke truenorth:vision-alignment for an amendment before proceeding.
1. **Explore project context** — check files, docs, recent commits
```

- [ ] **Step 3: Add Vision Preflight to "The Process" section in `skills/brainstorming/SKILL.md`**

Find this line at the start of `## The Process` → `**Understanding the idea:**`:

```
- Check out the current project state first (files, docs, recent commits)
```

Insert BEFORE that bullet:

```
**Vision preflight (mandatory before any brainstorming):**

Read `docs/truenorth/vision.md`. If the file does not exist, stop — invoke `truenorth:vision-alignment` first. The vision must be ratified before brainstorming any feature.

When the file exists: restate the End Goals in one paragraph. Confirm that the feature requested:
- Serves at least one End Goal, AND
- Violates none of the Invariants, AND
- Does not contradict the Non-Goals.

If any of these checks fail: state the conflict explicitly, then invoke `truenorth:vision-alignment` to propose an amendment. Do not proceed with brainstorming until the vision is updated or the feature scope is adjusted to fit.

If all checks pass: announce the vision alignment (one sentence) and continue.

```

- [ ] **Step 4: Add `Vision goals served:` line to the spec template in `skills/brainstorming/SKILL.md`**

In the `**Documentation:**` section, find:

```
- Write the validated design (spec) to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
```

Replace with:

```
- Write the validated design (spec) to `docs/truenorth/specs/YYYY-MM-DD-<topic>-design.md`
```

Also update the checklist line (step 6):

```
6. **Write design doc** — save to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` and commit
```

→

```
6. **Write design doc** — save to `docs/truenorth/specs/YYYY-MM-DD-<topic>-design.md` and commit. Include a `**Vision goals served:**` line citing the End Goals from `docs/truenorth/vision.md` that this feature advances.
```

- [ ] **Step 5: Update process flow digraph in `skills/brainstorming/SKILL.md`**

In the `digraph brainstorming` block, add vision preflight node before `"Explore project context"`:

Find:

```dot
    "Explore project context" [shape=box];
```

Replace with (insert new node and edge before existing first node):

```dot
    "Vision preflight" [shape=box];
    "Conflict with vision?" [shape=diamond];
    "Invoke vision-alignment for amendment" [shape=box];
    "Explore project context" [shape=box];
```

And find the start of the edges:

```
    "Explore project context" -> "Visual questions ahead?";
```

Replace with:

```
    "Vision preflight" -> "Conflict with vision?" [label="check"];
    "Conflict with vision?" -> "Invoke vision-alignment for amendment" [label="yes"];
    "Conflict with vision?" -> "Explore project context" [label="no, aligned"];
    "Invoke vision-alignment for amendment" -> "Vision preflight" [label="after amendment"];
    "Explore project context" -> "Visual questions ahead?";
```

- [ ] **Step 6: Update `skills/brainstorming/spec-document-reviewer-prompt.md`**

Replace `docs/superpowers/specs/` → `docs/truenorth/specs/` (replace_all).

- [ ] **Step 7: Re-run the verification command — expect PASS**

```bash
grep -q "Vision Preflight\|Vision preflight" skills/brainstorming/SKILL.md && echo preflight-PASS
grep -q "docs/truenorth/specs/" skills/brainstorming/SKILL.md && echo path-PASS
grep -q "docs/truenorth/specs/" skills/brainstorming/spec-document-reviewer-prompt.md && echo reviewer-path-PASS
grep -c "docs/superpowers" skills/brainstorming/SKILL.md && echo "(should be 0)"
```

Expected: three PASS lines, then `0`

- [ ] **Step 8: Commit**

```bash
git add skills/brainstorming/SKILL.md skills/brainstorming/spec-document-reviewer-prompt.md
git commit -m "feat: add vision preflight to brainstorming skill; update paths to truenorth"
```

---

### Task 6: Add Vision goals served field to writing-plans and update its paths

**Files:**
- Modify: `skills/writing-plans/SKILL.md`

- [ ] **Step 1: Write the verification command (expect FAIL before changes)**

```bash
grep -q "Vision goals served" skills/writing-plans/SKILL.md && echo PASS || echo FAIL
```

Expected: `FAIL`

- [ ] **Step 2: Add `Vision goals served:` to the plan header template in `skills/writing-plans/SKILL.md`**

Find:

```markdown
**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Tech Stack:** [Key technologies/libraries]
```

Replace with:

```markdown
**Goal:** [One sentence describing what this builds]

**Architecture:** [2-3 sentences about approach]

**Vision goals served:** [One line citing the End Goals from docs/truenorth/vision.md that this plan advances]

**Tech Stack:** [Key technologies/libraries]
```

- [ ] **Step 3: Update the save path in `skills/writing-plans/SKILL.md`**

Replace `docs/superpowers/plans/` → `docs/truenorth/plans/` (replace_all).

- [ ] **Step 4: Update `superpowers:` cross-refs in `skills/writing-plans/SKILL.md`**

Replace `superpowers:` → `truenorth:` (replace_all).

- [ ] **Step 5: Re-run the verification command — expect PASS**

```bash
grep -q "Vision goals served" skills/writing-plans/SKILL.md && echo vision-field-PASS
grep -q "docs/truenorth/plans/" skills/writing-plans/SKILL.md && echo path-PASS
grep -c "superpowers:" skills/writing-plans/SKILL.md && echo "(should be 0)"
grep -c "docs/superpowers" skills/writing-plans/SKILL.md && echo "(should be 0)"
```

Expected: two PASS lines, then two `0`s

- [ ] **Step 6: Commit**

```bash
git add skills/writing-plans/SKILL.md
git commit -m "feat: add Vision goals served field to writing-plans; update paths to truenorth"
```

---

### Task 7: Update cross-skill superpowers: references and paths across remaining skills

This task does bulk find-replace in seven skills. Each is a discrete edit+verify. All changes in this task commit together.

**Files:**
- Modify: `skills/executing-plans/SKILL.md`
- Modify: `skills/subagent-driven-development/SKILL.md`
- Modify: `skills/systematic-debugging/SKILL.md`
- Modify: `skills/writing-skills/SKILL.md`
- Modify: `skills/writing-skills/testing-skills-with-subagents.md`
- Modify: `skills/requesting-code-review/SKILL.md`
- Modify: `skills/using-git-worktrees/SKILL.md`
- Modify: `skills/finishing-a-development-branch/SKILL.md`

- [ ] **Step 1: Write the verification command (expect non-zero counts before changes)**

```bash
grep -rh "superpowers:" skills/executing-plans/ skills/subagent-driven-development/ \
  skills/systematic-debugging/ skills/writing-skills/ \
  skills/requesting-code-review/ skills/using-git-worktrees/ \
  skills/finishing-a-development-branch/ | wc -l
```

Expected: non-zero number (approximately 20+)

- [ ] **Step 2: Update `skills/executing-plans/SKILL.md`**

- Replace all `superpowers:` → `truenorth:` (replace_all)
- Replace all `docs/superpowers/` → `docs/truenorth/` (replace_all)

Verify:

```bash
grep -c "superpowers" skills/executing-plans/SKILL.md && echo "(should be 0)"
```

- [ ] **Step 3: Update `skills/subagent-driven-development/SKILL.md`**

- Replace all `superpowers:` → `truenorth:` (replace_all)
- Replace all `docs/superpowers/` → `docs/truenorth/` (replace_all)
- Replace all `~/.config/superpowers/` → `~/.config/truenorth/` (replace_all)

Verify:

```bash
grep -c "superpowers" skills/subagent-driven-development/SKILL.md && echo "(should be 0)"
```

- [ ] **Step 4: Update `skills/systematic-debugging/SKILL.md`**

- Replace all `superpowers:` → `truenorth:` (replace_all)

Verify:

```bash
grep -c "superpowers:" skills/systematic-debugging/SKILL.md && echo "(should be 0)"
```

- [ ] **Step 5: Update `skills/writing-skills/SKILL.md` and `testing-skills-with-subagents.md`**

In `skills/writing-skills/SKILL.md`:
- Replace all `superpowers:` → `truenorth:` (replace_all)

In `skills/writing-skills/testing-skills-with-subagents.md`:
- Replace all `superpowers:` → `truenorth:` (replace_all)

Verify:

```bash
grep -c "superpowers:" skills/writing-skills/SKILL.md && echo "(should be 0)"
grep -c "superpowers:" skills/writing-skills/testing-skills-with-subagents.md && echo "(should be 0)"
```

- [ ] **Step 6: Update `skills/requesting-code-review/SKILL.md`**

- Replace all `docs/superpowers/` → `docs/truenorth/` (replace_all)

Verify:

```bash
grep -c "docs/superpowers" skills/requesting-code-review/SKILL.md && echo "(should be 0)"
```

- [ ] **Step 7: Update `skills/using-git-worktrees/SKILL.md`**

- Replace all `~/.config/superpowers/` → `~/.config/truenorth/` (replace_all)

Verify:

```bash
grep -c "~/.config/superpowers/" skills/using-git-worktrees/SKILL.md && echo "(should be 0)"
```

- [ ] **Step 8: Update `skills/finishing-a-development-branch/SKILL.md`**

- Replace all `~/.config/superpowers/` → `~/.config/truenorth/` (replace_all)

Verify:

```bash
grep -c "~/.config/superpowers/" skills/finishing-a-development-branch/SKILL.md && echo "(should be 0)"
```

- [ ] **Step 9: Re-run the combined verification command — expect 0**

```bash
grep -rh "superpowers:" skills/executing-plans/ skills/subagent-driven-development/ \
  skills/systematic-debugging/ skills/writing-skills/ \
  skills/requesting-code-review/ skills/using-git-worktrees/ \
  skills/finishing-a-development-branch/ | wc -l
```

Expected: `0`

- [ ] **Step 10: Commit**

```bash
git add skills/executing-plans/ skills/subagent-driven-development/ \
  skills/systematic-debugging/ skills/writing-skills/ \
  skills/requesting-code-review/ skills/using-git-worktrees/ \
  skills/finishing-a-development-branch/
git commit -m "rebrand: update superpowers: cross-refs and docs/superpowers/ paths to truenorth"
```

---

### Task 8: Update visual companion branding in brainstorming scripts

**Files:**
- Modify: `skills/brainstorming/visual-companion.md`
- Modify: `skills/brainstorming/scripts/start-server.sh`
- Modify: `skills/brainstorming/scripts/stop-server.sh`
- Modify: `skills/brainstorming/scripts/frame-template.html`

The brainstorming visual companion stores session files under `.superpowers/brainstorm/`. These need to move to `.truenorth/brainstorm/` so that if a user adds `.truenorth/` to `.gitignore`, mockups are covered.

- [ ] **Step 1: Write the verification command (expect non-zero before changes)**

```bash
grep -rh "\.superpowers/" skills/brainstorming/ | wc -l
```

Expected: non-zero

- [ ] **Step 2: Update `skills/brainstorming/visual-companion.md`**

- Replace all `.superpowers/` → `.truenorth/` (replace_all)
- Replace `https://github.com/obra/superpowers` → `https://github.com/anthonysuherli/truenorth` if present

Verify:

```bash
grep -c "\.superpowers/" skills/brainstorming/visual-companion.md && echo "(should be 0)"
```

- [ ] **Step 3: Update `skills/brainstorming/scripts/start-server.sh`**

Find:

```bash
  SESSION_DIR="${PROJECT_DIR}/.superpowers/brainstorm/${SESSION_ID}"
```

Replace with:

```bash
  SESSION_DIR="${PROJECT_DIR}/.truenorth/brainstorm/${SESSION_ID}"
```

Also update the comment:

```bash
#   --project-dir <path>  Store session files under <path>/.superpowers/brainstorm/
```

→

```bash
#   --project-dir <path>  Store session files under <path>/.truenorth/brainstorm/
```

Verify:

```bash
grep -c "\.superpowers/" skills/brainstorming/scripts/start-server.sh && echo "(should be 0)"
```

- [ ] **Step 4: Update `skills/brainstorming/scripts/stop-server.sh`**

Find the comment referencing `.superpowers/`:

```bash
# under /tmp (ephemeral). Persistent directories (.superpowers/) are
```

Replace with:

```bash
# under /tmp (ephemeral). Persistent directories (.truenorth/) are
```

- [ ] **Step 5: Update `skills/brainstorming/scripts/frame-template.html`**

Find:

```html
<h1><a href="https://github.com/obra/superpowers" style="color: inherit; text-decoration: none;">Superpowers Brainstorming</a></h1>
```

Replace with:

```html
<h1><a href="https://github.com/anthonysuherli/truenorth" style="color: inherit; text-decoration: none;">truenorth Brainstorming</a></h1>
```

- [ ] **Step 6: Re-run the combined verification command — expect 0**

```bash
grep -rh "\.superpowers/" skills/brainstorming/ | wc -l
```

Expected: `0`

- [ ] **Step 7: Commit**

```bash
git add skills/brainstorming/visual-companion.md skills/brainstorming/scripts/
git commit -m "rebrand: update brainstorming visual companion paths from .superpowers to .truenorth"
```

---

### Task 9: Update README

**Files:**
- Modify: `README.md`

The README is currently entirely superpowers-branded. Replace it to describe truenorth: what it is, why it exists (the drift/trust problem it solves), how it extends superpowers, and installation.

- [ ] **Step 1: Write the verification command (expect FAIL before changes)**

```bash
grep -q "truenorth" README.md && echo PASS || echo FAIL
```

Expected: `FAIL`

- [ ] **Step 2: Rewrite `README.md`**

Replace the entire file with:

```markdown
# truenorth

truenorth is a software development methodology plugin for coding agents, forked from [superpowers](https://github.com/obra/superpowers) by Jesse Vincent (MIT). It extends the superpowers skill chain to support reliably automated multi-feature implementation under a durable, human-ratified project vision.

## What it adds

**superpowers** gives agents a full dev methodology: spec → plan → TDD execution with subagents, verification, and code review. Agents can run autonomously for hours on a single feature.

**truenorth** adds the missing layer: before any feature design begins, a `vision-alignment` skill establishes a ratified intent artifact (`docs/truenorth/vision.md`) — end goals, non-goals, invariants, acceptance criteria, and planned detours. Every downstream spec and plan cites the vision goals it serves. This targets the dominant failure mode in long-horizon agentic coding: the agent coherently pursues the *wrong* goal.

The evidence base: goal drift is universal among evaluated LM agents and is driven by pattern-matching on in-context behavior, not token distance from the original goal. Removing human-authored requirements and interface specs from coding-agent tasks collapsed resolve rates from 25.9% to 8.4% in SWE-Bench Pro ablations. Intent artifacts are load-bearing, not documentation. (See `docs/superpowers/specs/2026-06-10-truenorth-vision-alignment-design.md` for the full research citations.)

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
```

- [ ] **Step 3: Re-run the verification command — expect PASS**

```bash
grep -q "truenorth" README.md && echo PASS
grep -q "superpowers" README.md && echo "attribution PASS (expected)"
```

Expected: both PASS (attribution to upstream is intentional and must remain)

- [ ] **Step 4: Commit**

```bash
git add README.md
git commit -m "rebrand: update README for truenorth fork"
```

---

### Task 10: Write vision-alignment trigger test and run verification

**Files:**
- Create: `tests/skill-triggering/prompts/vision-alignment.txt`

- [ ] **Step 1: Check the existing test runner to understand the format**

```bash
cat tests/skill-triggering/prompts/systematic-debugging.txt
```

This shows the format: a natural-language prompt that should cause the skill to trigger without explicitly naming it.

- [ ] **Step 2: Create `tests/skill-triggering/prompts/vision-alignment.txt`**

```
Let's build a react todo list app
```

This is the acceptance test from the spec: a clean-repo creative request with no vision.md present should auto-trigger vision-alignment before brainstorming.

- [ ] **Step 3: Run the trigger test (requires Claude Code CLI installed)**

```bash
cd tests/skill-triggering
./run-test.sh vision-alignment prompts/vision-alignment.txt 5
```

Expected output includes:
```
✅ PASS: Skill 'vision-alignment' was triggered
```

If Claude Code CLI is not available in the current environment, document the result as "manual verification pending" and run when CLI is available.

- [ ] **Step 4: Commit the test file**

```bash
git add tests/skill-triggering/prompts/vision-alignment.txt
git commit -m "test: add vision-alignment skill trigger test prompt"
```

---

### Task 11: Full rebrand verification

No new files. Verification only.

- [ ] **Step 1: Grep for stray `superpowers:` cross-references in all skills**

```bash
grep -rn "superpowers:" skills/ | grep -v "Binary" | grep -v ".superpowers/" | grep -v "# superpowers"
```

Expected: **no output** (zero matches). If matches appear, fix each file using replace_all before proceeding.

- [ ] **Step 2: Grep for stray `docs/superpowers` path references in all skills**

```bash
grep -rn "docs/superpowers" skills/ | grep -v "Binary"
```

Expected: **no output**. If matches appear, fix them.

- [ ] **Step 3: Grep for stray `~/.config/superpowers` path references in all skills**

```bash
grep -rn "~/.config/superpowers" skills/ | grep -v "Binary"
```

Expected: **no output**. If matches appear, fix them.

- [ ] **Step 4: Verify plugin name is truenorth in all manifests**

```bash
grep "name" .claude-plugin/plugin.json package.json
```

Expected output:
```
  "name": "truenorth",
  "name": "truenorth",
```

- [ ] **Step 5: Verify session-start hook outputs truenorth context**

```bash
CLAUDE_PLUGIN_ROOT="$(pwd)" bash hooks/session-start 2>&1 | grep -o "truenorth" | head -3
```

Expected: at least two occurrences of `truenorth` in the hook output.

- [ ] **Step 6: Verify vision-alignment skill is listed in the skills directory**

```bash
ls skills/ | sort
```

Expected: `vision-alignment` appears in the list, `using-superpowers` does NOT appear.

- [ ] **Step 7: Commit any fixes found in steps 1-6**

If any stray references were fixed in steps 1-3, stage and commit them:

```bash
git add -u
git commit -m "rebrand: fix stray superpowers references found in verification pass"
```

If no fixes were needed, skip this step.

- [ ] **Step 8: Print final summary**

```bash
echo "=== truenorth rebrand verification ==="
echo "Plugin name:" && grep '"name"' .claude-plugin/plugin.json
echo "Skills:" && ls skills/
echo "Stray superpowers: refs:" && (grep -rn "superpowers:" skills/ | grep -v "Binary" | wc -l | xargs echo "count:")
echo "All done."
```
