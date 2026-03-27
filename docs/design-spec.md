# Teaching DS About SubAgents — Design Spec

**Date:** 2026-03-27
**Author:** Surahli
**Status:** APPROVED

## Overview

Prepare teaching materials (Confluence pages + HTML slides) to teach all DS in the company about SubAgents.

**Target audience:** All DS, mixed levels of AI agent understanding. Most know what an agent is, but lack deep architectural understanding.

**Goal:** People will understand what a SubAgent is, why we want to use it, what the difference between SubAgent vs main agent vs skills is, and how to set up SubAgents effectively.

## Deliverables

### 1. HTML Slides (10-min Loom video)
- Built using slides skill (https://github.com/AAAAAAAJ/slides)
- Pre-recorded demo clip embedded (30-60 sec showing subagent dispatch)
- ~11 slides, Problem-First narrative arc with a "show don't tell" demo moment

### 2. Confluence Pages (15-min reading max)
- Delivered as markdown files, user converts to Confluence manually
- Parent page + 3 child pages
- SubAgent fundamentals are the core; Skills vs SubAgent comparison is advanced content

## Approach

**Problem-First (Approach B) with demo moment from Approach C:**
Open with the pain everyone feels → reveal context as root cause → SubAgent as the architectural fix → real example → how to get started. Demo clip lands at the ~6-7 min mark after concepts are established.

## Slide-by-Slide Narrative

### Slide 1 — Title
"Why Your Agent Gets Dumber Mid-Session"
Subtitle: Understanding SubAgents — the architectural fix for context overload
Author name, date, team

### Slide 2 — The Pain
"Have you noticed this?" → Agent works great for the first few tasks, then starts forgetting instructions, repeating mistakes, or producing lower-quality output.
Visual: a quality curve that degrades over time/conversation length.

### Slide 3 — Root Cause: Context is a Finite Desk
The desk analogy: your agent's context is like a work desk with fixed size. Every tool call, every file read, every intermediate result piles onto the desk. Eventually it can't find what it needs.
Visual: clean desk → cluttered desk → overwhelmed brain.
Source: @dotey (Ref 01)

### Slide 4 — What is a SubAgent?
The restaurant analogy: you're the restaurant owner doing everything alone (buying, prepping, cooking, cashier, delivery). That's your main agent today.
SubAgent = hiring specialized staff. Each handles one job, in their own workspace, reports back the result.
Visual: one overwhelmed person → team of specialists.
Source: @aehyok (Ref 07)

### Slide 5 — How SubAgents Work
Architecture diagram:
```
You → Main Agent (understands, plans, verifies)
         ├→ SubAgent 1 (isolated context, does task, returns result)
         └→ SubAgent 2 (isolated context, does task, returns result)
```
Key point: SubAgents do NOT share context with the main agent. They get a task prompt, execute independently, return a summary. Intermediate mess stays on their desk.
Source: @hooeem (Ref 04)

### Slide 6 — Why This Matters
Side-by-side comparison:
- **Without SubAgent:** Main agent accumulates all intermediate context → quality degrades
- **With SubAgent:** Main agent only sees clean results → context stays lean → quality stays high

Callback to desk analogy: two separate desks instead of one cluttered desk.
Source: @dotey (Ref 01), WeChat article (Ref 06)

### Slide 7 — Demo Clip (30-60 sec)
Pre-recorded clip showing a subagent being dispatched in Claude Code. The audience sees: main agent delegates → subagent runs in isolation → result comes back. Brief annotation overlay explaining what's happening.

### Slide 8 — Real Example: Newsletter Pipeline
Flow diagram:
```
Main Agent (writes article, clean context)
  ↑ results only          ↑ results only
  SubAgent 1              SubAgent 2
  (exports references     (creates outline
   from Readwise/Flomo)    from references)
```
Each subagent has: its own model, its own instructions, its own context. Main agent only sees the folder with exported content + outline. Zero noise from API calls, file operations, etc.
Source: WeChat article (Ref 06)

### Slide 9 — When to Use SubAgents
Decision checklist:
- ✅ Task can be decomposed into independent pieces
- ✅ Intermediate process is noisy/verbose (lots of tool calls, file reads)
- ✅ You don't need the main agent to see every intermediate step
- ✅ Task could use a cheaper/different model
- ❌ Task is simple (< 3 tool calls)
- ❌ You need the main agent's full context to complete the task
- ❌ Tight back-and-forth needed between steps

### Slide 10 — Get Started Today
Three concrete actions:
1. **Try it:** Next time you have a multi-step task, ask Claude Code to dispatch a subagent
2. **Read more:** [link to Confluence pages]
3. **Think about your workflows:** What repetitive multi-step work could you decompose?

### Slide 11 — Resources
Links to Confluence child pages + key references

## Confluence Page Structure

### Parent: "SubAgents — What Every DS Should Know"
Brief overview (2-3 min read):
- What this guide covers
- TL;DR: SubAgents = isolated child agents that handle subtasks independently, keeping your main agent's context clean
- Link to the Loom video
- Navigation to child pages

### Child 1: "What Are SubAgents & When to Use Them" (~5 min read)
Core concepts section:
- What is an Agent recap (1 paragraph)
- What is a SubAgent — definition, restaurant analogy, desk analogy
- How SubAgents work — architecture diagram, isolated context, message passing
- Key rule: SubAgents do NOT share memory with main agent (from @hooeem)

When to use section:
- Decision checklist (same as slide 9, expanded with examples)
- DS-specific examples:
  - Code review as subagent
  - Data pipeline QA steps
  - Research/exploration tasks
  - Multi-file refactoring
- When NOT to use (simple tasks, tight coupling needed)

Sources: Refs 01, 04, 07

### Child 2: "Setting Up SubAgents in Claude Code" (~5 min read)
Practical setup:
- How to define a subagent (file structure, frontmatter)
- Model delegation: Opus for complex, Sonnet for standard, Haiku for grunt work
- Example subagent definition (code snippet)
- Using worktrees for parallel execution
- Tips from Boris Cherny (Ref 08): worktrees, plan mode, reusable skills

Practical tips:
- Scope each subagent to 4-5 tools max (from @hooeem)
- Always verify subagent results before using them
- Use file system for communication on complex handoffs

Sources: Refs 03, 04, 05, 08

### Child 3: "Advanced: Skills vs SubAgent & Combining Them" (~5 min read)
Skills vs SubAgent comparison:
- Full comparison table (translated from @yan5xu, Ref 02/09)
- Skills = internalized capability (plugins/lazy-loading)
- SubAgent = externalized execution (microservices/delegation)
- Software architecture parallel: monolith vs microservices

The 1+1>2 pattern: Skills INSIDE SubAgents:
- Key insight from WeChat article: Skills stabilize SubAgent output
- Skills provide step-by-step guidance → SubAgent executes reliably
- Example: newsletter pipeline with Skills defining each subagent's workflow

Advanced techniques:
- Expand then compress (brainstorm → meeting minutes)
- File system relay (pass addresses not content)
- Claude Code rewind trick (save state → reset → reference file)
- Parallel fan-out pattern (Manus wide-research style)

Sources: Refs 01, 02, 06

## Reference Materials
All distilled and translated in `/references/`:
- 00-synthesis.md — Cross-cutting themes and teaching level breakdown
- 01 through 09 — Individual source distillations

## Time Budget

| Deliverable | Estimated Reading/Viewing Time |
|-------------|-------------------------------|
| Loom video (slides) | 10 min |
| Parent page | 2-3 min |
| Child 1: What & When | 5 min |
| Child 2: Setup Guide | 5 min |
| Child 3: Advanced | 5 min |
| **Total reading** | **~15 min max** |

## Implementation Notes
- HTML slides: use `slides` skill from https://github.com/AAAAAAAJ/slides
- Demo clip: user records separately, embeds in slides
- Diagrams: use mermaid or inline SVG in slides
- Confluence conversion: user handles manually from markdown output
