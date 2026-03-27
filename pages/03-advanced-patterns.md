# Advanced: Skills vs SubAgent & Combining Them

This page is for power users who want to understand the full architecture of agent capabilities, and the powerful pattern of combining Skills with SubAgents.

## Skills vs SubAgent: The Full Comparison

Before diving into the combo, let's understand what each does independently.

### What are Skills?

Skills are **packaged knowledge** that load into the agent's context on demand. Think of them as instruction manuals that the agent reads when it needs a specific capability.

```
.claude/skills/
└── data-analysis/
    ├── SKILL.md          # Instructions: how to analyze data
    ├── templates/         # Output templates
    └── scripts/           # Helper scripts
```

**Key property:** Skills load into the **current agent's** context. The agent itself performs the work using the skill's instructions.

### The Comparison Table

| Dimension | Skills | SubAgent |
|-----------|--------|----------|
| **Where capability lives** | Main agent is enhanced (new instructions in its context) | Capability runs in a separate agent |
| **Context** | Shared — skill instructions join the main conversation | Isolated — SubAgent has its own context |
| **Visibility** | White box — you see intermediate reasoning | Black box — you only see the final result |
| **Bottleneck** | Prompt grows longer, instructions may conflict | Invocation latency, cost, info loss at handoff |
| **Engineering analogy** | Plugin / library imported into your code | Microservice called via API |
| **Best for** | Moderate tasks, need conversational coherence | Complex/noisy tasks, need context isolation |

### When to Use Each

**Use Skills when:**
- The task isn't overly complex
- You need the main agent to maintain full conversational context
- The skill instructions are small (won't bloat the context)
- Example: loading a "code review checklist" that the main agent follows

**Use SubAgents when:**
- The subtask generates a lot of intermediate noise
- The task can be fully specified in a self-contained prompt
- You want to use a different (cheaper) model
- Example: dispatching a SubAgent to search 50 files and summarize findings

### The Software Architecture Parallel

This is the same tradeoff software architects face:

```
Skills = Monolithic architecture
  ├── Everything in one process
  ├── Shared memory (fast, coherent)
  └── Gets messy at scale

SubAgent = Microservice architecture
  ├── Isolated processes
  ├── Communicate via messages (clean, but overhead)
  └── Scales better for complex systems
```

## The Magic: Skills Inside SubAgents (1+1 > 2)

Here's the key insight that makes the combination powerful:

> **The best use case for Skills is actually inside SubAgents.**

### Why?

- **SubAgent alone:** Output can be unstable. Without clear instructions, the SubAgent may produce inconsistent results.
- **Skill alone in main agent:** Useful, but not much different from writing a good prompt.
- **Skill loaded into a SubAgent:** The Skill provides step-by-step guidance and output format. The SubAgent provides context isolation. Together, you get **stable, high-quality output without polluting your main context.**

### Real Example: Newsletter Creation Pipeline

A real-world pipeline that uses Skills inside SubAgents to produce a weekly newsletter:

```
┌─────────────────────────────────────────────────────────────┐
│                    MAIN AGENT (Claude)                       │
│  • Creates folder structure                                  │
│  • Receives clean results from SubAgents                     │
│  • Writes final article with clean, minimal context          │
│                                                              │
│  Context contains: folder structure + reference content       │
│  + outline + style guide = CLEAN                             │
└──────────┬───────────────────────┬──────────────────────────┘
           │                       │
    ┌──────▼──────────┐    ┌──────▼──────────┐
    │   SubAgent 1    │    │   SubAgent 2    │
    │   + Export Skill│    │   + Outline Skill│
    │                 │    │                  │
    │  Model: Turbo   │    │  Model: Thinking │
    │  (fast, code)   │    │  (deep reasoning)│
    │                 │    │                  │
    │  Skill has:     │    │  Skill has:      │
    │  - Export scripts│    │  - Analysis guide│
    │  - API configs  │    │  - Writing style │
    │  - Output format│    │  - Template      │
    │                 │    │                  │
    │  Intermediate:  │    │  Intermediate:   │
    │  API calls,     │    │  Content analysis,│
    │  file ops,      │    │  comparisons,    │
    │  error handling │    │  draft outlines  │
    │  → ALL ISOLATED │    │  → ALL ISOLATED  │
    └─────────────────┘    └─────────────────┘
```

**Result:** The main agent's context only contains:
1. The folder structure it created
2. Exported reference content (from SubAgent 1)
3. The writing outline (from SubAgent 2)
4. A style guide

None of the intermediate API calls, file operations, content analysis, or error handling leaks into the main context. Article quality is high because the writing context is clean.

**Without this architecture:** All the export noise, analysis noise, and outline drafting noise would accumulate in the main agent's context, actively degrading the final article quality.

## Advanced Hybrid Techniques

### 1. Expand Then Compress

Like a 2-hour brainstorm meeting: the whiteboard fills up with drafts, debates, and rejected ideas. But the meeting minutes contain only 3 conclusions.

**Agent version:**
1. Load a Skill into the main agent
2. Execute the skill's workflow (lots of tool calls, intermediate results)
3. Summarize the entire process into a brief conclusion
4. "Compress" — fold the skill-load-to-result process away, keeping only the conclusion

**When to use:** When you need Skill-level guidance but the process generates too much context.

### 2. File System as Relay Station

Like managing an outsourcing team: you don't cram all requirements into one Slack message. You say "requirements doc is at this link."

**Agent version:**
- Main agent writes task details to a file, tells SubAgent "instructions at `/tmp/task.md`"
- SubAgent reads the file, executes, writes result to `/tmp/result.md`
- Main agent reads the result file
- Both sides keep their contexts lean

**When to use:** When task descriptions or results are too large for inline prompt passing.

### 3. The Rewind Trick (Claude Code specific)

When context is getting full:
1. Have Claude summarize current work into a document
2. Use rewind to roll back to before the heavy work started
3. Tell Claude: "I already finished this, the record is at this file path"

Context is cleared, but results are preserved. Like running a marathon, drawing a map of the route, teleporting back to the start with full energy and the map.

**When to use:** When you've burned through too much context on research/exploration and need to continue with a clean slate.

## Context Engineering: The Five Strategies

Understanding SubAgents and Skills requires understanding the five strategies for managing agent context:

| Strategy | What It Does | Implementation |
|----------|-------------|----------------|
| **Offloading** | Move knowledge out of context until needed | Skills (load on demand, not always) |
| **Isolation** | Give subtasks their own context | SubAgents |
| **Compression** | Summarize long context into shorter form | Expand-then-compress pattern |
| **Retrieval** | Pull in context only when relevant | RAG, file system reads |
| **Caching** | Reuse computed context across calls | KV cache, session persistence |

Skills = primarily an **offloading** strategy.
SubAgents = primarily an **isolation** strategy.
The hybrid patterns combine both.

## Key Takeaways

1. **Skills add knowledge; SubAgents add workers.** They solve different problems.
2. **Skills inside SubAgents is the power pattern.** It stabilizes SubAgent output while maintaining isolation.
3. **Match model to task.** Expensive models for reasoning, cheap models for execution.
4. **The competition is shifting** from "how many tools can your agent use" to "how elegantly does it manage context."
5. **Agent architecture mirrors software architecture.** The monolith vs. microservice tradeoff applies directly.

---

**Back to:** [SubAgents — What Every DS Should Know](00-parent-subagents-for-ds.md)
