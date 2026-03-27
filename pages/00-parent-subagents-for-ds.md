# SubAgents — What Every DS Should Know

## TL;DR

A **SubAgent** is an isolated child agent that handles a subtask independently, then returns only the result to the main agent. Your main agent's context stays clean, its reasoning stays sharp, and complex multi-step workflows become manageable.

Think of it like this: instead of one data scientist doing data collection, cleaning, analysis, visualization, and writing the report all in one notebook that's 2000 cells long — you split the work across focused notebooks, each handling one stage, passing clean outputs to the next.

## Why This Matters for DS

If you've used Claude Code, Cursor, or any AI coding agent for more than a few sessions, you've probably noticed: **the agent gets worse as the conversation gets longer.** It forgets earlier instructions, repeats mistakes, or produces lower-quality output.

This isn't a bug — it's a fundamental constraint. AI agents have a **finite context window** (working memory), and every tool call, file read, and intermediate result fills it up. SubAgents solve this by isolating noisy work into separate contexts.

## What's in This Guide

| Page | Reading Time | Who It's For |
|------|-------------|-------------|
| [What Are SubAgents & When to Use Them](01-what-and-when.md) | 5 min | Everyone |
| [Setting Up SubAgents in Claude Code](02-setup-guide.md) | 5 min | Active Claude Code users |
| [Advanced: Skills vs SubAgent & Combining Them](03-advanced-patterns.md) | 5 min | Power users who want to go deeper |

## Watch the Overview

[Loom Video: Why Your Agent Gets Dumber Mid-Session (10 min)](#) — covers the core concepts with diagrams and a live demo.

## Key Concepts at a Glance

```
You (human)
  └→ Main Agent (understands your request, plans, delegates, verifies)
         ├→ SubAgent 1 (isolated context — does Task A, returns result)
         ├→ SubAgent 2 (isolated context — does Task B, returns result)
         └→ SubAgent 3 (isolated context — does Task C, returns result)
```

**Three things to remember:**
1. SubAgents have **isolated context** — they don't see the main agent's conversation history
2. Communication is **explicit** — you must tell the SubAgent everything it needs via the task prompt
3. Only the **result** comes back — all intermediate noise stays in the SubAgent's context

---

*Last updated: 2026-03-27*
