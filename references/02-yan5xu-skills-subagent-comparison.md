# Reference 2: Skills vs SubAgent — Technical Comparison

**Source:** [@yan5xu](https://x.com/yan5xu/status/2003618544735649947) — Dec 24, 2025
**Engagement:** 104 likes, 13 RTs, 92K views (in reply thread with @dotey)

## Skills vs SubAgent Comparison Table

| Dimension | Skills (Inject into Current Agent) | Sub-agent (External Executor/Toolification) |
|-----------|-----------------------------------|-------------------------------------------|
| **Where capability lives** | Main agent itself is enhanced (prompt/tools/rules change) | Capability lives in another agent (main agent just calls it) |
| **Context relationship** | Shared context (prone to "pollution/bloat", but more coherent) | Isolated context (main agent stays cleaner, but info passing needs design) |
| **Execution visibility** | Usually more "white box" (main agent continues reasoning, can reuse intermediate info) | Usually more "black box" (main agent gets result, process not exposed) |
| **Performance bottleneck** | Prompt grows longer, instruction conflicts, routing/retrieval overhead | Invocation latency, cost, failure/retry, cross-agent info loss |
| **Engineering analogy** | More like "plugins/modes/lazy-loaded tool packs" | More like "microservices/functions/delegated executors" |
| **Best scenarios** | Task isn't overly complex, need conversational coherence, need main agent in continuous control | Sub-tasks are complex/time-consuming/multi-tool/multi-step, need isolation and reusable execution |

## Key Insights from @yan5xu

### On Skills
- Focus: **Prompt discovery & lazy loading**
- Changes current agent's capabilities while maintaining full context
- Best when task complexity is moderate (loading multiple skills causes performance degradation)
- Example: Main agent as router → loads scene-specific skill → enters "YouTube summary mode" or "PPT writing mode"

### On SubAgent
- Also has a discovery process, but focus is **process compression**
- Execution happens outside current agent
- To the current agent, a SubAgent is just a tool (function call) — only request/response

### Hybrid Approach
Load skill → execute → get skill result → **compress the tool-use process** between the skill-loading node and the result node. Keeps the result, discards the process.

### File System Communication
SubAgent can use the filesystem for partial bidirectional communication:
- Main agent instructions: use document addresses, not inline content
- SubAgent returns: status/deliverable/decision point + document address for process log
- Main agent decides what to load based on decision points

### Claude Code Rescue Trick
After loading a skill and completing its work:
1. Have CC summarize the process into a document (can be a fixed slash command)
2. Rewind/roll back to before the skill was loaded
3. Say "I've completed this, documentation is at XXX"
4. Useful for rescuing context when nearly exhausted
