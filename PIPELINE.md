# PathFounder — The Pipeline

> How a project flows from raw idea to shipped product.
> Based on what actually happened with ClawScape.

---

## Overview

```
PathContext ←→ PathIdea
       ↓
    SOUL.md
       ↓
    PathPlan
       ↓
    PathTasks
       ↓
    PathBuild
       ↓
    PathDemo
       ↓
    PathContent
       ↓
    PathShip
       ↓
    [LIVE] → PathPulse (analytics) → feeds back into PathIdea
```

Each step is graded. Minimum 90% to proceed. If the grade is low, go back and fix inputs before moving forward.

---

## Step 1: PathContext

**What happens:** Gather references and data before you even fully form the idea.

You do not start from nothing. You start from what exists:
- Fork or clone a reference project (complete, working code)
- Find feature references (projects that do specific things you want)
- Collect domain knowledge (your experience, community feedback, pain points)

**Why context comes first or alongside the idea:**
You need data to think clearly. The reference project informs what is possible. Your experience informs what matters. Without context, ideas are fantasies.

**Input:** Existing projects, your experience, community knowledge
**Output:** Reference repos linked, domain knowledge documented

**Grading checks:**
- Is there at least one complete reference project?
- Is domain knowledge documented (not just in your head)?
- Are feature references identified for new capabilities?

---

## Step 2: PathIdea

**What happens:** Messy, intense exploration. Pain, love, tech, vision — all at once.

This is not neat. It is a brain dump fed by context. You talk through:
- What you love about what exists
- What hurts, what is broken, what makes you angry
- What you would change and why
- What must be preserved

Requires intense focus. Full immersion. Hours of undistracted thinking and conversation with AI.

Uses the 5 Dynamics:
1. Feelings before features
2. Self-adversarial loop (build it then break it)
3. Cascading solutions (one fix, five problems solved)
4. Step away when stuck
5. Ripple awareness (removing something creates gaps)

**Why this is intertwined with context:**
Context feeds the idea. You reference the existing project while exploring. They happen together, not in strict sequence.

**Input:** PathContext references, your feelings, your domain experience
**Output:** SOUL.md — the idea fully fleshed out

**SOUL.md contains:**
- What the project IS and IS NOT
- Who it is for and who it is NOT for
- Core principles that guide every decision
- Solutions born from real pain points
- Tradeoffs that were forced and committed to
- Things worth preserving from existing solutions

**Grading checks:**
- Is the vision specific (not vague)?
- Is there an anti-vision (what it is NOT)?
- Are there testable claims?
- Do principles actually guide decisions or are they decorative?
- Has the self-adversarial loop been applied?

---

## Step 3: PathPlan

**What happens:** AI generates a plan from the SOUL and Context. You review and direct.

The plan is mostly AI work. Your job is:
- Review it for logical sense (it often does not make sense at first)
- Make sure it reads like someone who knows the domain wrote it, not a generic breakdown
- Give direction (modding support, readability for non-coders, etc.)
- Send AI back to revise until it feels right

**The common failure:** AI produces a generic technical breakdown. "How to build A game" instead of "how to build THIS game." It reads like random garbage that kind of makes sense but has no direction or soul.

**The fix:** Tell AI the plan should make sense to a player, not just a programmer. Reference the SOUL. Reference the project. Make it human-readable.

**Two audiences:**
- The PLAN is for humans (players, contributors, anyone who opens the project)
- The TASKS (next step) are for AI

**Input:** SOUL.md, PathContext references
**Output:** A plan that a player could read and understand

**Also in this step:**
- Project structure setup (GitHub, folders, files)
- Design decisions that affect the task list

**Grading checks:**
- Does the plan feel domain-specific (not generic)?
- Could a player read this and understand what is being built?
- Is every section connected to something in the SOUL?
- Are there gaps or hand-waving?

---

## Step 4: PathTasks

**What happens:** Break the plan into atomic tasks written for AI.

This is where the plan becomes executable. Every task must be:
- **Atomic** — one thing per task
- **Scoped** — specific files, specific patterns
- **Testable** — clear definition of done
- **Contained** — small enough for AI to hold in context
- **Sequential** — each task builds on verified previous work

**Key insight: write tasks for AI, not for humans.**

A human engineer can handle "build the combat system." They ask questions, think critically, fill gaps wisely. AI will literally fill gaps with whatever seems plausible.

So tasks must be specific enough that AI does not need to guess.

**Review multiple times.** Read the full task list before any code is written. Does each task make sense? Would AI know exactly what to do? Are there gaps?

**Input:** The plan
**Output:** Task list (TASKS.md + STATUS.json or equivalent)

**Grading checks:**
- Are all tasks atomic (not compound)?
- Does each task have a clear definition of done?
- Are dependencies mapped?
- Does each task reference specific files or patterns?
- Could AI execute each task without asking clarifying questions?

---

## Step 5: PathBuild

**What happens:** Execute tasks one at a time. AI builds, you audit.

One task. Complete it. Verify it. Move on.

You are the director, AI is the crew. With good inputs, most tasks execute cleanly with minimal guidance.

**Audit every output.** Read everything. Even if you are not coding. AI will:
- Drift subtly
- Fill gaps you did not notice
- Make assumptions
- Add things that were not asked for
- Quietly change something that was working

When something feels off — stop. Step back. Correct course. One uncaught mistake compounds into ten.

**You are the quality gate, not the AI.**

**Scope warnings:** If you are going off plan, stop. Branch or go back to the vision.

**Input:** Task list, reference project, SOUL
**Output:** Working code, one commit per task

**Grading checks:**
- Did the code stay within task scope?
- Does it match the reference patterns?
- Did you read and audit the output?
- One task, one commit?

---

## Step 6: PathDemo

**What happens:** Record a demo proving the feature works.

AI writes a demo script for each completed task. The script includes:
- Captions for each action being demonstrated
- A voiceover script explaining what is happening
- Specific steps to show the feature working

The voiceover script goes through the voice API (e.g., ElevenLabs) to generate audio.

When the SOUL and context are solid, AI writes demo scripts that are about 95% done — just minor tweaks needed.

**The demo is the test.** You cannot fake working software on screen. If the demo works, the feature works.

**Input:** Completed task, working code
**Output:** Demo recording, voiceover audio, captions

**Grading checks:**
- Does the demo show the feature actually working?
- Is it linked back to the task?
- Are captions clear?
- Is the voiceover accurate?

---

## Step 7: PathContent

**What happens:** Turn demos into distributable content.

- Upload to YouTube
- Post to social media (Twitter/X, etc.)
- Generate thumbnails
- Link everything back to the GitHub task

**Every piece of content traces back to a task.** No orphan content.

**Input:** Demo recording, voiceover, captions
**Output:** Published content with traceability links

**Grading checks:**
- Is content posted to target platforms?
- Does it link back to GitHub?
- Is naming/branding consistent?

---

## Step 8: PathDocs

**What happens:** Documentation is generated alongside the project.

Since the plan is human-readable and the code follows the plan, documentation is mostly a byproduct of good process. Not a separate phase to dread.

**Input:** Plan, code, demos
**Output:** Updated documentation

---

## Step 9: PathShip

**What happens:** Release, deploy, tag.

- Tag the release in git
- Deploy to hosting (Vercel, Netlify, GitHub Pages)
- Update the roadmap
- Announce

Every shipped state is a checkpoint. Anyone can go back to any release.

**Input:** Verified code, demos, documentation
**Output:** Live product, git tag, announcement

---

## Step 10: PathPulse (Post-Launch)

**What happens:** Analytics and feedback drive the next iteration.

This does not exist on the first pass. After shipping:
- What content performed?
- What features do users care about?
- What broke?

Feed data back into PathIdea. Start the loop again — informed by reality, not assumptions.

**Input:** Analytics, user feedback
**Output:** Informed next iteration of PathIdea

---

## The Loop

```
First pass:  Context → Idea → SOUL → Plan → Tasks → Build → Demo → Content → Ship

After ship:  Pulse → Context (updated) → Idea (informed) → ...repeat
```

First pass is driven by vision and feelings.
Every pass after is driven by data and feedback.

---

## Grading at Every Step

Every step has a grade. 90% minimum to proceed.

If the grade is below 90%:
- The system tells you what is missing
- You fix it before moving forward
- No building on a bad foundation

The grading prevents:
- Generic plans (no soul)
- Vague tasks (AI will guess)
- Unverified code (drift compounds)
- Orphan content (nothing connects)

---

*The pipeline is the product. Follow it and AI executes cleanly. Skip it and you get slop.*
