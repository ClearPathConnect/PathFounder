# PathFounder — The Process

> This is not theory. This is what actually worked when building ClawScape.
> Documented through interview, not imagination.

---

## The Core Insight

**AI output quality is bounded by input quality.**

When the inputs were complete, clear, and structured — AI executed tasks 95-99% correct on the first try. When they were not, AI filled gaps with whatever seemed right. The entire PathFounder process exists to make inputs complete before building begins.

---

## Phase 1: The Vision Block to Sculpture

The vision does not start as a plan. It starts as a block of stone. The process carves it through intense interview.

### Intense Focus

This is not a casual process. It requires total immersion — not doing anything else. Just thinking and working out answers and questions with AI. Attacking pain points. Preserving things you praise about what already exists. Hours of focused, undistracted work.

The quality of the output is directly proportional to the intensity of the focus.

### Start With Feelings, Not Features

Do not start with "design a game" or "build an app." Start with:
- **What do you love?** What existing things do you use and why?
- **What hurts?** What pain points make you angry?
- **What do you hate?** What do existing solutions get wrong?
- **What do you praise?** What works so well it must be preserved?

Every feature should trace back to a feeling. If it does not come from love or pain, question whether it belongs.

### The 5 Dynamics

These are the forces that shape the vision:

#### 1. Feelings Before Features
Start with emotion. "What hurts?" comes before "what should we build?" Pain points are clearer than aspirations. Build solutions from frustrations, not fantasies. But also preserve what you love — do not throw out what works.

#### 2. Self-Adversarial Loop
Build an idea, then immediately try to break it.

"But what if someone exploits this by..."
"What happens when a bad actor does..."
"What is the loophole here?"

Then fix it simpler. Not more complex — simpler. Repeat until you cannot break it.

This loop is the engine of the entire process.

#### 3. Cascading Solutions
Sometimes one decision accidentally solves five problems. Recognize when this happens.

Example from ClawScape: Ironman economy killed begging, power creep, pay-to-win, alt abuse, and scamming — all at once. One decision, five problems eliminated.

When you find a cascading solution, protect it. Build around it. It is the foundation.

#### 4. Step Away
The best idea in a 3-hour session came from leaving the keyboard and going to church. Not every problem is solved in the conversation.

Know when to stop. Think somewhere else. Come back with clarity.

PathFounder should tell people: "Stop. Go think. Come back."

#### 5. Ripple Awareness
The flip side of cascading solutions. When you remove something major, it creates ripples. Other things depended on it.

If you take away a major feature, you probably created gaps that AI will silently fill with garbage — because your plan no longer accounts for what was there.

Either fill the gap intentionally or add references for the new direction.

---

### The Interview Process

The vision is carved through intense questioning:

- **Force tradeoffs** — "You cannot have both. Which matters more?"
- **Push back hard** — Challenge every answer. See if it holds.
- **Demand commitment** — "Which one?" not "what do you think?"
- **Be realistic but creative** — There is most likely a solution.
- **Do not accept the first answer** — Dig deeper. Ask why. Ask again.

The right collaborator does not get defensive when challenged. They get sharper. Pushback is fuel, not friction.

AI has good suggestions — but think them through. Do not feel the need to have every answer yourself, but do not blindly accept either.

### Output of Phase 1

A SOUL document that captures:
- What the project IS and IS NOT
- Who it is for and who it is NOT for
- Core principles that guide every decision
- Solutions born from real pain points
- Tradeoffs that have been forced and committed to
- Things worth preserving from existing solutions

---

## Phase 2: Context Loading

Before building, give AI everything it needs to understand the world.

### Feed a Complete Reference Project

AI needs to see a finished thing. Not documentation about how something works — the actual working code.

- Fork/clone the reference project
- Point AI at specific files and patterns
- Let AI understand HOW things work, not just WHAT to build

If you do not know the domain well, stay closer to the reference. The less you know, the more you need a complete example to guide the AI.

### Feature References

Beyond the main reference project, find projects that implement specific features you want. AI can learn patterns from multiple sources:

- **Project reference** — the overall architecture (e.g., 2004scape/Server)
- **Feature references** — specific implementations of features you want to add

### Build the Context Document

Structure everything AI needs to know:
- What exists already
- What the tech stack is
- What decisions have been made
- Where files live
- How to run and test things

---

## Phase 3: Tasks for Machines

### Make the Task List for AI, Not for Humans

This is the biggest insight most people miss.

**For a human engineer, you would write:**
- "Build the combat system"
- They ask questions, think critically, fill gaps wisely
- They are more aware, they would not literally fill in code to complete a vague task

**For AI, you write:**
- Exactly which files to create or modify
- Reference specific patterns from the codebase ("do it like this file does it")
- Define precisely what done looks like
- Keep scope tiny enough to fit in AI context window

A human would not literally fill in lines of code to complete a vague task — they would push back, ask questions, think. AI will literally fill gaps with whatever seems plausible. So do not leave gaps.

You would overload a human with a ton of data or messy systems. AI handles large data fine — as long as it is structured.

### Task Properties
- **Atomic** — one thing per task
- **Scoped** — specific files, specific patterns
- **Testable** — clear definition of done
- **Contained** — small enough for AI to hold entirely in context
- **Sequential** — each task builds on verified previous work

### Review the Task List Multiple Times

Iterate on the PLAN, not the code. Read through the task list. Does it make sense? Are there gaps? Would AI know exactly what to do for each task?

The review happens before a single line of code is written.

---

## Phase 4: Execution

### One Task at a Time

No multi-agent chaos. One task. Complete it. Verify it. Move on.

You still need to guide and choreograph AI to a degree. You are the director, AI is the crew. But with good enough inputs, most tasks execute cleanly with minimal guidance.

### Audit Every Output

**Read everything AI produces.** Even if you are not coding. Every output gets reviewed.

This is non-negotiable. You cannot miss a step. AI will:
- Drift from the plan subtly
- Fill gaps you did not notice
- Make assumptions that seem reasonable but are not
- Add things that were not asked for
- Quietly change something that was working

When something feels off — stop immediately. Step back. Correct course before continuing. One uncaught mistake compounds into ten.

This is why multi-agent does not work for this process. You cannot audit five things at once. One task, one output, one review. That is how nothing slips through.

**You are the quality gate, not the AI.**

### Verify With Demos

Do not trust — prove. Every task should produce something you can see working.

- Did the feature actually work?
- Does it match what the task described?
- Does it break anything else?

The demo is the test. You cannot fake working software on screen.

### Scope Warnings

If you are going off the project scope — stop. Either:
- Create a branch (checkpoint what works)
- Recognize you are in uncharted territory
- Go back to the vision and make sure the new direction is intentional

---

## Phase 5: Save and Iterate

### Git Tags as Checkpoints

Every working demo state gets tagged. Anyone can go back to any point.

### The Feedback Loop

After shipping, analytics and feedback drive the next iteration:
- What content performed?
- What features do users care about?
- What broke?

Feed it back into the process. Start from feelings again.

---

## Summary

```
1. Intense focus — full immersion, no distractions
2. Start with feelings (love/hate/pain/praise)
3. Carve the vision through intense interview
4. Attack your own ideas (self-adversarial loop)
5. Find cascading solutions (one fix, many problems solved)
6. Know when to step away
7. Feed complete reference projects
8. Write tasks for AI (tiny, specific, testable)
9. Review the plan multiple times before building
10. Execute one task at a time
11. Audit every output — read everything, catch drift, step back
12. Verify everything with working demos
13. Save checkpoints
14. Iterate with data
```

**The process is the product. The documents are the artifact. The working software is the proof.**

---

*Documented from the actual process of building ClawScape, February 2026.*
