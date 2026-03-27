# Synthesis: Key Themes Across All References

## Reference Index

| # | Author | Title | Key Contribution |
|---|--------|-------|-----------------|
| 01 | @dotey (宝玉) | Skills vs SubAgent: Two Paths | Core framework + desk analogy + 3 advanced hybrid techniques |
| 02 | @yan5xu | Technical Comparison Table | Skills=lazy-loading, SubAgent=process-compression, hybrid=compress-after-skill |
| 03 | @affaanmustafa | Longform Claude Code Guide | Token optimization via subagent model delegation (Opus/Sonnet/Haiku) |
| 04 | @hooeem | Claude Architect Domains | Subagents = isolated context (no shared memory), tool design, error propagation |
| 05 | @LawrenceW_Zen | Building SubAgent Tutorial | Step-by-step: Claude + Codex via tmux, practical "agent team from zero" |
| 06 | WeChat article | Agent Pipeline with Skills + SubAgent | Key insight: Skills are *designed for* SubAgents (1+1>2), real pipeline demo, 5 context strategies |
| 07 | @aehyok | What is SubAgent (Plain Language) | Restaurant analogy, content pipeline example, when to use/not use |
| 08 | @bcherny | Claude Code Team Tips | Worktrees for parallelism, plan mode, reusable skills as SubAgent instructions |
| 09 | Images | Visual Diagrams | Illustration + comparison table from @dotey/@yan5xu thread |

## Cross-Cutting Themes

### Theme 1: The Context Problem (All references)
Every reference converges on the same fundamental issue: **AI agents have limited working memory (context), and how you organize it determines what they can accomplish.**

- @dotey: "Desk" analogy — fixed-size desk, more stuff = harder to find things
- @aehyok: Restaurant owner doing everything = chaos from multitasking
- @hooeem: "Subagents do NOT share memory with coordinator" (exam anti-pattern)
- @affaanmustafa: Modular codebase = fewer tokens = better reasoning
- WeChat article: 5 context strategies — offloading (Skills), compression, retrieval (RAG), isolation (SubAgent), caching

### Theme 2: Skills = Depth, SubAgent = Breadth (Refs 1, 2, 7)
- **Skills** internalize capability: agent learns new things, but context grows
- **SubAgents** externalize execution: agent delegates, context stays clean, but loses visibility
- Neither is universally better — it's a **tradeoff between coherence and cleanliness**

### Theme 3: Software Architecture Parallels (Refs 1, 2, 7)
Multiple authors independently draw the same analogy:
- Skills ≈ **monolithic function** with shared state
- SubAgent ≈ **microservices** with isolated state and API contracts
- The old architecture questions (shared global vars vs. strict isolation) are back

### Theme 4: Cost/Token Optimization (Refs 3, 5, 6)
SubAgents enable **model-tier delegation:**
- Complex planning → Opus (expensive, powerful)
- Standard coding → Sonnet (medium)
- Grunt work → Haiku or external models like Codex (cheap)
- @LawrenceW_Zen: literally built a tool to dispatch tasks to free Codex tier
- WeChat article: maps task type to model — code-heavy→turbo, reasoning→thinking, research→thinking-turbo

### Theme 5: Skills + SubAgent = 1+1 > 2 (Refs 1, 2, 6)
The most powerful pattern is combining Skills *inside* SubAgents:
- **WeChat article's key insight:** "The best use case for Skills is actually inside SubAgents." Skills stabilize SubAgent output by providing step-by-step guidance and defined output format.
- Skills alone in main agent ≈ writing better prompts (marginal improvement)
- Skills inside SubAgent = "magical chemical reaction" (major quality + stability improvement)

Hybrid techniques:
1. **Expand then compress** — Load skill, execute, fold process into summary
2. **File system relay** — Pass addresses not content
3. **Rewind trick** — Save state to file, reset context, reference the file

### Theme 6: Practical Setup Patterns (Refs 5, 8)
- **tmux** for visible parallel execution
- **git worktrees** for isolated parallel sessions
- **Slash commands/skills** as reusable SubAgent instructions
- **Plan mode** for complex tasks before execution

## Key Concepts for Teaching (Ordered by Complexity)

### Level 1: Fundamentals (Everyone must understand)
- What is an Agent? What is a SubAgent?
- The context/desk analogy
- Skills vs SubAgent: when to use which

### Level 2: Practical Application (For active users)
- Setting up subagents in Claude Code
- Model delegation (Opus/Sonnet/Haiku)
- tmux-based visible execution
- When SubAgent adds value vs. overhead

### Level 3: Advanced Patterns (For power users)
- Hybrid Skills + SubAgent patterns
- File system communication
- Context compression techniques
- DAG-based multi-agent orchestration
- Error propagation and partial failure handling

### Theme 7: Real Pipeline Architecture (Ref 6 — flagship example)
The WeChat article provides the most complete end-to-end example:
- **Newsletter creation pipeline:** SubAgent1 (export references) → SubAgent2 (create outline) → Main Agent (write article)
- Each subagent has: its own Skill (step-by-step instructions), its own model (matched to task type), isolated context
- Main agent only sees: folder structure + exported content + outline + style guide
- Result: "If all steps happened in one agent, the export step's intermediate data would be actively harmful to article quality"

## Recurring Analogies (Useful for Teaching DS Audience)
1. **Desk analogy** — Context = desk space. Skills pile papers on your desk. SubAgents have their own desks.
2. **Restaurant analogy** — Owner doing everything vs. specialized staff
3. **Software architecture** — Monolith vs. microservices
4. **Meeting analogy** — Full brainstorm notes vs. meeting minutes only
5. **Outsourcing team** — Send doc links, not full requirements in one message
6. **Marathon + teleport** — Save progress map, reset energy, continue with map
7. **Newsletter pipeline** — Export→Outline→Write, each step isolated with specialized model (from Ref 6)
8. **Data pipeline** — DS-friendly: SubAgents are like stages in a data pipeline (extract→transform→load), each with its own environment
