# PathFounder

**Build companies, not just code.**

PathFounder is part of [ClearPathConnect](https://github.com/ClearPathConnect) — a framework for organizing your life and work with AI.

---

## The Problem

Your AI project turned to slop because your inputs were slop.

Everyone's felt it:
- Start excited
- AI generates stuff fast
- Looks good at first
- Then it drifts
- Then it contradicts itself
- Then you're debugging AI garbage
- Project dies or becomes unmaintainable

They blame the AI. But the AI was just filling gaps left open.

## The Solution

**Grade your inputs first. If they're not ready, we tell you. Fix them. Then the AI executes cleanly.**

No slop. No drift. No hallucination.

---

## How It Works

```
PathIdea ──→ PathContext ──→ PathPlan ──→ PathTasks ──→ PathBuild
    ↓            ↓              ↓            ↓            ↓
  Grade        Grade          Grade        Grade        Grade
  ✓ ⚠ ✗        ✓ ⚠ ✗          ✓ ⚠ ✗        ✓ ⚠ ✗        ✓ ⚠ ✗
                                                         ↓
                               PathDemo ←────────────────┘
                                  ↓
                             PathContent
                                  ↓
                              PathDocs
                                  ↓
                              PathShip ──────→ [LIVE]
```

Every step is graded. You can't skip ahead with garbage inputs.

---

## Core Pipeline

| Module | Purpose |
|--------|---------|
| **PathIdea** | Massage raw idea into something concrete |
| **PathContext** | Gather context, reference repos, research |
| **PathPlan** | Create the vision (SOUL.md, PLAN.md) |
| **PathTasks** | Atomic, testable tasks with dependencies |
| **PathBuild** | AI-assisted execution with guardrails |
| **PathDemo** | VTuber, recording, voice, video proof |
| **PathContent** | Social, YouTube, distribution |
| **PathDocs** | Auto documentation |
| **PathShip** | Releases, deployment |

## Cross-Cutting Systems

| System | Purpose |
|--------|---------|
| **PathChain** | Checkpoints, save states, traceability |
| **PathBrand** | Icons, banners, assets, domain |
| **PathShop** | Merch, print-on-demand |
| **PathRoadmap** | Public roadmap, changelog |

## Engines (from ClearPathConnect)

| Engine | Purpose |
|--------|---------|
| **ClearGrade** | Quality checking at every step |
| **ClearSync** | Consistency across GitHub, files, content |
| **ClearChoice** | Decision making support |
| **ClearSpirit** | Ethics, responsible AI |

---

## Grading System

Before AI builds anything, your inputs are graded:

```
═══════════════════════════════════════
PATHFOUNDER INPUT ASSESSMENT
═══════════════════════════════════════

SOUL.md .............. C+
  Structure: B (missing anti-vision)
  Specificity: D (7 vague statements)
  Testability: C (40% of claims testable)

CONTEXT.md ........... B
  Structure: A
  Completeness: B (missing tech stack)
  
TASKS.md ............. D
  Atomic: F (tasks too big)
  Testable: D (no success criteria)
  Dependencies: C (partially mapped)

OVERALL: C
───────────────────────────────────────
⚠ NOT RECOMMENDED TO PROCEED

Fix these first:
1. Add anti-vision to SOUL.md
2. Replace vague statements with specifics
3. Break down tasks into atomic units
4. Add success criteria to each task
═══════════════════════════════════════
```

The AI refuses to build until you pass. That's the enforcement.

---

## Status Indicators

Every module shows health:

```
PathFounder Dashboard

PathIdea     ✓ Good
PathContext  ⚠ Might have a problem
PathPlan     ✗ Problem (blocked)
PathTasks    ○ Waiting
```

- ✓ **Good** — passed grade, no issues
- ⚠ **Warning** — review suggested
- ✗ **Problem** — must fix before proceeding
- ○ **Waiting** — blocked by previous step

---

## Feedback Loop

First pass is linear (no data yet).

After you ship, analytics drive the next iteration:

```
PathPulse (analytics)
    ↓
"Demo 003 got 10x views"
    ↓
PathIdea (informed by data)
    ↓
Next iteration...
```

---

## The Chain (PathChain)

Everything is traceable:

```
YouTube Video: "Movement Demo"
└── Has GitHub link? ✓
    └── Issue exists? ✓
        └── Links to task? ✓
            └── Task completed? ✓
                └── Has commit? ✓
                    └── Demo recorded? ✓

ALIGNED ✓
```

No orphan content. Everything connects back to a task.

Git tags for every demo. Anyone can checkout any state:

```bash
git checkout demo-003
npm install
npm run dev
# Playing demo 003
```

---

## Philosophy

- **Front-load the thinking.** Then AI just executes.
- **One task = one commit.** No scope creep.
- **Grading prevents slop.** Can't proceed with garbage.
- **The demo is the test.** You can't fake working software.
- **Everything connects.** Full traceability.

---

## Status

🚧 **Rough draft** — This is early documentation. The system is being built.

## Part of ClearPathConnect

PathFounder is one domain in the [ClearPathConnect](https://github.com/ClearPathConnect) ecosystem:

- **PathFounder** — Business, shipping products (you are here)
- **PathLife** — Health, routine, chores
- **PathDive** — Spiritual exploration
- **PathRelations** — Relationships, community
- **PathArt** — Creative work

---

*PathFounder — Build companies, not just code.*
