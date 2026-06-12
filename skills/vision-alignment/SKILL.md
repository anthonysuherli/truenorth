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
