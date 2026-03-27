# Reference 1: Two Paths to Stronger AI Agents — Skills vs SubAgent

**Source:** [@dotey (宝玉)](https://x.com/dotey/status/2003712630582612066) — Dec 24, 2025
**Engagement:** 671 likes, 146 RTs, 92K views

## Core Thesis

There are two completely different paths to making an AI Agent stronger:

1. **Skills (Internalized Capabilities)** — Install skills directly into the agent's brain. Like giving your agent plugins.
2. **SubAgent (Outsourced Capabilities)** — Dispatch junior workers to do tasks. The main agent only reviews results.

## The Desk Analogy (Context Management)

Think of an AI's context as a **work desk** with fixed size. The more you pile on, the harder it is to find what you need.

### Skills Mode (One Shared Desk)
- All capability descriptions live on the same desk
- **Pros:** Information flows freely. Main agent sees all intermediate results. Reasoning stays coherent.
- **Cons:** Desk gets messy fast. Prompt grows longer. Capabilities may conflict. AI starts making mistakes.

### SubAgent Mode (Separate Desks)
- SubAgent works at its own desk. Delivers only the final result back.
- Intermediate drafts and files stay on the SubAgent's desk.
- **Pros:** Main agent's desk stays clean.
- **Cons:** Need to design information handoff carefully. Critical info can get lost in transfer.

This is the **context pollution problem** — not a metaphor, but a real engineering bottleneck.

## When to Use Which

| Scenario | Use Skills | Use SubAgent |
|----------|-----------|-------------|
| Task isn't very complex | Yes | |
| Need main agent in full control | Yes | |
| Lazy-load scene modes (YouTube summary, PPT writing) | Yes | |
| Sub-task is heavy/time-consuming | | Yes |
| Intermediate process is verbose | | Yes |
| Chrome DevTools debugging (huge tool descriptions) | | Yes |

## Advanced Techniques (Hybrid Approaches)

### 1. "Expand Then Compress"
Like a 2-hour brainstorm meeting: whiteboard is covered with drafts, debates, rejected ideas. But the meeting minutes only contain 3 conclusions. The intermediate process was vital for reaching the result, but is noise for future execution.

**Agent version:** Load a skill → execute → get result → fold/compress the entire skill-load-to-result process, keeping only the final conclusion. Like attending a meeting but only keeping the minutes.

### 2. File System as Relay Station
Like managing an outsourcing team: you don't cram all requirements into one message. You say "requirements doc is at this link, go read it." Deliverables come back the same way: "code is in this repo, deploy docs here."

**Agent version:** Main agent sends task with document address (not full content). SubAgent returns a brief status summary + address of detailed record. Main agent decides whether to read details. Both sides stay lean.

### 3. Claude Code Rewind Trick (from @yan5xu)
When context is nearly exhausted: have Claude summarize current work into a document → use rewind to roll back to before the task started → tell it: "I already finished this, the record is in this file."

Like running a marathon, running out of stamina near the finish: draw a map of the route you've covered, save it, teleport back to the start with full energy, and say "I know the way — map's right here." Context is cleared, but results are preserved.

## Key Insight

> The competition in AI agents is shifting from "how many tools can you call" to **"how elegantly you manage context."**
>
> Agent architecture design shares many parallels with software architecture:
> - Giant monolithic function vs. modular microservices?
> - Shared global variables for convenience vs. strict state isolation for cleanliness?
>
> These old questions are back, wearing new clothes.
