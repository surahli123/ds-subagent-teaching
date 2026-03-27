# Reference 9: Visual Diagrams — Skills vs SubAgent

**Source:** Images from @dotey tweet thread (Dec 2025)
**Files:** `G86d6-mXAAAwBpe.jpeg` (illustration), `G85IW7DagAAbkUL.png` (comparison table)

## Image 1: Illustration — "Two Paths for AI Agent to Get Stronger"

### Layout Description
A brain (representing the Main Agent) sits in the center with two paths branching out:

**Path 1: SKILLS (Internalized Capabilities)** — Left side
- Shows skills being "stuffed into the brain" (PPT writing, data analysis, translation)
- "Install skills yourself, stuff them directly into the brain"
- The brain's work desk gets cluttered with all the skill materials

**Path 2: SUBAGENT (Outsourced Capabilities)** — Right side
- Shows a separate smaller brain with a hard hat (worker)
- "Dispatch junior workers, only look at reports"
- Two separate desks: Main Agent's desk (clean) and SubAgent's desk (with intermediate drafts)

### Key Annotations in the Illustration

**Skills side (left desk):**
- Context/Workspace shared
- Pros: Coherent reasoning
- Cons: Desk gets messy, prompt grows long, capabilities may conflict

**SubAgent side (right desk):**
- Main agent's desk stays clean
- Final result (PPT) comes back
- Intermediate drafts don't pollute main context
- Pros: Clean main desk
- Cons: Need to design info passing, risk of info loss

### Advanced Techniques Box (Bottom Center)
1. **Expand then compress** — Brainstorm/process → only keep meeting minutes/conclusions
2. **File system relay station** — Pass document addresses, not full details
3. **Claude Code trick (Rewind method)** — Save work summary → teleport/rewind → resume with map

### Bottom Line Quote
> "The competitive edge is shifting from 'number of tools called' to 'elegantly managing context.' Like software architecture: is it a giant function or microservices?"

## Image 2: Comparison Table (Chinese → English Translation)

| Dimension | Skills (Inject into Current Agent) | Sub-agent (External Executor/Toolification) |
|-----------|-----------------------------------|-------------------------------------------|
| Where capability lives | Main agent itself is enhanced (prompt/tools/rules change) | Capability in another agent (main agent only calls it) |
| Context relationship | Shared context (prone to "pollution/bloat", also more coherent) | Isolated context (main agent cleaner, cost = info passing design) |
| Execution visibility | Usually "white box" (main agent continues reasoning, reuses intermediate info) | Usually "black box" (main agent gets result, process not exposed) |
| Performance bottleneck | Prompt grows long, instruction conflicts, routing/retrieval overhead | Invocation latency, cost, failure/retry, cross-agent info loss |
| Engineering analogy | "Plugins/modes/lazy-loaded tool packs" | "Microservices/functions/delegated executors" |
| Best scenarios | Not overly complex, need conversational coherence, need main agent in continuous control | Complex/time-consuming/multi-tool/multi-step, need isolation & reusable execution |
