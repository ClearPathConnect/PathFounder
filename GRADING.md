# PathFounder — Grading Criteria

> Every step in the pipeline is graded. 90% minimum to proceed.
> Some criteria are weighted heavier because they matter more.

---

## How Scoring Works

- Each step has criteria worth a total of 100 points
- Higher-weight criteria are the ones that matter most
- Score honestly: full points, half points, or zero
- 90%+ = proceed. Below 90% = fix before moving forward.

**Full points** — Yes, clearly defined, could explain to a stranger
**Half points** — Partially there, vague, needs refinement
**Zero** — Not addressed at all

---

## PathContext — 100 points

*Do you have enough data to think clearly?*

| Weight | Criteria | Points |
|--------|----------|--------|
| Heavy | At least one complete reference project (working code, not docs) | 30 |
| Heavy | Domain knowledge documented (pain points, experience, not just in your head) | 30 |
| Heavy | Feature references identified (projects that do specific things you want) | 20 |
| Normal | References are accessible (forked, cloned, links work) | 10 |
| Normal | Clear notes on what to USE vs what to IGNORE in the reference | 10 |

**Total: 100**

**Key question:** If AI reads your context, can it understand the world it is building in?

---

## PathIdea / SOUL — 100 points

*Is your vision clear enough to predict the end result?*

| Weight | Criteria | Points |
|--------|----------|--------|
| Heavy | Clear vision — you can see the end result as an extension of the reference scope | 25 |
| Heavy | Guardrails defined — what keeps the project on the road toward that vision | 20 |
| Heavy | Self-adversarial tested — you tried to break every major idea and fixed it simpler | 20 |
| Normal | Anti-vision defined — what the project is NOT | 10 |
| Normal | Target audience specific (not "everyone" or "gamers") | 5 |
| Normal | Anti-audience defined — who this is NOT for | 5 |
| Normal | Pain points documented — what drove each feature decision | 10 |
| Light | Things to preserve from existing solutions identified | 5 |

**Total: 100**

**Key question:** Can you predict what the end result looks like? Is the road visible?

---

## PathPlan — 100 points

*Does the plan feel like someone who knows the domain wrote it?*

| Weight | Criteria | Points |
|--------|----------|--------|
| Heavy | Plan is domain-specific (not a generic technical breakdown) | 25 |
| Heavy | Plan reads like a player/user would understand it | 20 |
| Heavy | Every section connects back to something in the SOUL | 20 |
| Normal | Project structure defined (GitHub, folders, files) | 10 |
| Normal | No gaps or hand-waving (every step is concrete) | 15 |
| Light | Design decisions documented that affect the task list | 10 |

**Total: 100**

**Key question:** If a player read this plan, would they understand what is being built and why?

---

## PathTasks — 100 points

*Can AI execute every task without guessing?*

| Weight | Criteria | Points |
|--------|----------|--------|
| Heavy | Tasks are atomic — one thing per task, no compound tasks | 20 |
| Heavy | Each task has a clear definition of done | 20 |
| Heavy | Tasks fit in AI context window (small enough to hold entirely) | 15 |
| Heavy | Tasks are in optimal logical order (layered like a cake, foundations first) | 15 |
| Normal | Tasks reference specific files or patterns from the codebase | 10 |
| Normal | Dependencies mapped (what must be done before what) | 10 |
| Light | No overlapping tasks (each task is unique work) | 5 |
| Light | Task list has been reviewed multiple times before building starts | 5 |

**Total: 100**

**Key question:** If you hand AI one task, can it complete it without asking a single clarifying question?

---

## PathBuild — 100 points

*Is execution clean and verified?*

| Weight | Criteria | Points |
|--------|----------|--------|
| Heavy | Every output was read and audited (nothing skipped) | 25 |
| Heavy | Code stays within task scope (no scope creep) | 20 |
| Heavy | Verified with working demo (not just "it compiled") | 20 |
| Normal | One task = one commit | 10 |
| Normal | Matches patterns from the reference project | 10 |
| Normal | Caught and corrected AI drift before it compounded | 10 |
| Light | No unasked-for additions or "improvements" | 5 |

**Total: 100**

**Key question:** Did you read everything AI produced and verify it works?

---

## PathDemo — 100 points

*Is there proof the feature works?*

| Weight | Criteria | Points |
|--------|----------|--------|
| Heavy | Demo shows the feature actually working (not a mockup) | 30 |
| Heavy | Demo is linked back to the task it proves | 20 |
| Normal | Captions explain what is being demonstrated | 15 |
| Normal | Voiceover script is accurate to what is shown | 15 |
| Normal | Demo is recorded and saved (not just live tested) | 10 |
| Light | Quality is watchable (not broken, glitchy, or confusing) | 10 |

**Total: 100**

**Key question:** Could someone watch this demo and understand what was built?

---

## PathContent — 100 points

*Is the content distributed and traceable?*

| Weight | Criteria | Points |
|--------|----------|--------|
| Heavy | Content is posted to at least one platform | 25 |
| Heavy | Content links back to GitHub (task, commit, or issue) | 25 |
| Normal | Naming and branding is consistent across platforms | 15 |
| Normal | Thumbnail or preview exists | 10 |
| Normal | Git tag created for this demo state | 15 |
| Light | Cross-posted to additional platforms | 10 |

**Total: 100**

**Key question:** Can you trace this content back to the task that created it?

---

## PathShip — 100 points

*Is it deployed, tagged, and announced?*

| Weight | Criteria | Points |
|--------|----------|--------|
| Heavy | Product is live and accessible | 30 |
| Heavy | Git tag marks this release state | 20 |
| Normal | Deployment is stable (not crashing) | 15 |
| Normal | Roadmap or changelog updated | 15 |
| Normal | Announcement posted | 10 |
| Light | Previous release still accessible via tag | 10 |

**Total: 100**

**Key question:** Is it live, tagged, and traceable?

---

## Overall Project Grade

Average all completed steps:

```
PathContext:  ___%
PathIdea:    ___%
PathPlan:    ___%
PathTasks:   ___%
PathBuild:   ___%
PathDemo:    ___%
PathContent: ___%
PathShip:    ___%
─────────────────
Overall:     ___%
```

The overall grade shows project health at a glance.

Steps not yet reached show as "---" (not graded yet).

---

## Grade Thresholds

| Score | Status | Action |
|-------|--------|--------|
| 90-100% | Proceed | Move to next step |
| 70-89% | Warning | Review flagged items before proceeding |
| Below 70% | Blocked | Must fix before moving forward |

---

*Grading prevents slop. If it does not pass, do not proceed.*
