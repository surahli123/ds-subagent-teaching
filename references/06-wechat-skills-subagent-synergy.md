# Reference 6: Building an Agent Pipeline with SubAgent + Skills (Best Practice)

**Source:** [WeChat Article](https://mp.weixin.qq.com/s/dHyiq1mAHv61FHDpbbPL5Q) — Nov 12, 2025
**Author:** 草稿拾遗 (Newsletter author using Claude Code + Kimi-K2)
**Claim:** Saved 90% of article writing time using this pipeline

## Core Thesis

By combining Claude Code's **Skills** and **SubAgent** features with Kimi-K2 models, you can design an **Agent pipeline** where specialized workers handle different stages of a complex task — each with its own context, tools, and model.

> "As long as you have an SOP, there's no work an agent can't complete."

## Understanding Claude Code as an Agent

Claude Code is an agent with four pillars:
1. **Environment** — Local file system (currently the best-fit environment for agents)
2. **Tasks** — CoT-driven: receives instruction → auto-plans → executes step-by-step
3. **Tools** — ReAct-driven: CLI, file read/write, web search, web fetch, MCP connections
4. **Memory** — Two types: CLAUDE.md (persistent rules) + conversation context (short-term)

### Claude Code's Context Architecture

Divided into **Context** (actually enters the model's window) and **Engineering** (code-level design, not context):

**Context items:**
- System prompt (built-in, not modifiable)
- Tools (system tools + MCP tools)
- CLAUDE.md files (the "memory" and "work manual")
- Skills (loaded on demand)
- Messages (multi-turn conversation)
- SubAgent (isolated child agent, returns only results)

**Engineering items:**
- Slash commands (text shortcuts)
- Hooks (5 lifecycle event triggers)
- Plugins (bundles of MCP + commands + subagents + skills + hooks for team sharing)

## What Skills Really Are: Context Offloading

### The Attention Problem
Model attention doesn't scale linearly with context length. Due to Transformer architecture:
- Each additional token increases inference cost quadratically
- Even with 128K-1M context windows, quality degrades as context grows
- In single-turn scenarios this is tolerable, but in **Agent (multi-turn ReAct) scenarios, it's disastrous** — each loop adds context, compounding errors

### Five Context Engineering Strategies
1. **Offloading** — Move context results into the environment (this is what Skills do)
2. **Compression** — Summarize context
3. **Retrieval** — RAG-style supplementation
4. **Isolation** — Independent sub-tasks for specific subagents (this is what SubAgents do)
5. **Caching** — KV cache to reduce token consumption

### How Skills Work
```
skill-folder/
├── SKILL.md (required) — Skill description
├── reference.md (optional) — Reference docs
├── examples.md (optional) — Usage examples
├── scripts/
│   └── helper.py (optional) — Executable scripts
└── templates/
    └── template.txt (optional) — Templates
```

SKILL.md has YAML frontmatter (name + description) at the top. **By default, only the name and description enter the context.** The full SKILL.md content is loaded only when the skill is actually needed.

> **Skills are fundamentally a context offloading strategy.** Instead of cramming everything into CLAUDE.md (loaded every time), package specialized knowledge as Skills that load only when triggered.

### Practical Example
Author's CLAUDE.md had 2000+ words covering: plugins, file structure, common tasks, templates, Templater usage, Base database usage, dev guidelines, best practices. But most of this isn't needed every time.

**Solution:** Extract Templater, Base, and template instructions into separate Skills → CLAUDE.md stays lean → multi-turn agent performance improves.

## What SubAgent Really Is: Context Isolation

### The Multi-Turn Problem
```
Standard Agent flow:
System prompt
 → Think → Execute → Observe (ReAct loop)
 → Think → Execute → Observe
 → ... (context grows each loop)
 → Eventually: context overloaded, errors increase
```

### SubAgent Solution
```
Main Agent:
 → Think → Execute → Observe
 → "SubAgent1, go handle this"
       SubAgent1: Think → Execute → Observe → "Done, here's the result"
 → "SubAgent2, your turn"
       SubAgent2: Think → Execute → Observe → "Done, here's the result"
 → Observe results → Report to human
```

**Communication is like workplace communication:** You give a colleague the "context" they need, they return a result. Not everything is shared.

**Example:** A meeting-notes SubAgent:
- **Input:** Full meeting recording
- **Output:** A meeting summary document

## The Key Insight: Skills + SubAgent = 1+1 > 2

> **The best use case for Skills is actually inside SubAgents.**

### Why This Combination Works
- **Problem with SubAgent alone:** Output is too unstable/unpredictable
- **What Skills add:** Step-by-step guidance, script references, defined output format
- **Result:** Skills stabilize SubAgent output. Skills are arguably *designed for* SubAgents.

> "If you put Skills in the main agent, it's useful but not much different from writing prompts yourself. But put Skills *inside* a SubAgent, and you get a magical 1+1>2 chemical reaction."

## Real-World Pipeline: Newsletter Creation

### The Old Manual Workflow (8 steps)
1. Open Flomo, Notion, Readwise, Reader — review recent reading
2. Select content worth sharing, write recommendation notes
3. Select thoughts worth sharing, expand into paragraphs
4. Edit personal life experiences section
5. Fix typos
6. Re-read, adjust phrasing and rhythm
7. Format
8. Publish

### The New Agent Pipeline

```
┌─────────────────────────────────────────────┐
│              MAIN AGENT (Claude)             │
│  • Creates folder structure                 │
│  • Receives results from subagents          │
│  • Writes final article (clean context!)    │
└─────────┬──────────────┬────────────────────┘
          │              │
    ┌─────▼─────┐  ┌────▼──────┐
    │ SubAgent1 │  │ SubAgent2 │
    │ Reference │  │ Outline   │
    │ Export    │  │ Creator   │
    │           │  │           │
    │ Model:    │  │ Model:    │
    │ kimi-k2-  │  │ kimi-k2-  │
    │ turbo     │  │ thinking  │
    │           │  │           │
    │ Skill:    │  │ Skill:    │
    │ export    │  │ outline   │
    │ scripts   │  │ writing   │
    │ (flomo,   │  │ guide     │
    │ readwise, │  │           │
    │ jike)     │  │           │
    └───────────┘  └───────────┘
```

### SubAgent 1: Reference Content Export
- **Skill contains:** Python scripts for Flomo, Jike, Readwise, Reader export
- **Model:** kimi-k2-turbo-preview (fast, good at code, fixed workflow)
- **Output:** Exported content files + export report

### SubAgent 2: Outline Creation
- **Skill contains:** Content analysis methods, writing style guide, article template
- **Model:** kimi-k2-thinking (needs deep reading and reasoning, unfixed flow)
- **Output:** Writing outline saved to file system

### Main Agent: Article Writing
Only sees:
1. The folder structure it created
2. Exported reference content (from SubAgent 1)
3. The writing outline (from SubAgent 2)
4. Writing style guide

**No intermediate noise from export scripts, API calls, content analysis, etc.** Context is clean → article quality is high.

### Why This Architecture Matters
> "If all four steps happened in the same agent, there would be massive useless context accumulation. The export step's intermediate data — API responses, file operations, error handling — is not just useless for article writing, it's *actively harmful.*"

## Model Selection Strategy

| Task Type | Model Choice | Reason |
|-----------|-------------|--------|
| Code-heavy, fixed workflow | kimi-k2-turbo-preview | Fast, good at coding |
| Complex reasoning, unfixed flow | kimi-k2-thinking | Deep thinking, tool use |
| Research, moderate thinking | kimi-k2-thinking-turbo | Lighter thinking model |
| General Q&A | kimi-k2-turbo-preview | Speed |

## SubAgent Patterns Beyond This Example

- **Sequential pipeline** (this article): SubAgent1 → SubAgent2 → Main Agent writes
- **Parallel fan-out** (Manus wide-research): Multiple SubAgents search simultaneously, results aggregated
- **Hierarchical delegation:** Main Agent → Coordinator SubAgent → Worker SubAgents

## Closing Insight

> "This pipeline on the surface just revived my newsletter. But thinking ahead — as Agent and model technology develops, having dozens of agents work for us will become the norm. The question you should be asking: **what work of yours right now could an agent handle?**"

> As an individual, the two most important abilities are: **minimum necessary knowledge** (knowing enough to direct agents) and **taste for your domain** (judging output quality). Set up a process → let agents work → inspect results → judge quality.
