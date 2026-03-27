# Reference 3: The Longform Guide to Everything Claude Code (SubAgent Excerpts)

**Source:** [@affaanmustafa (cogsec)](https://x.com/affaanmustafa/status/2014040193557471352) — Jan 21, 2026
**Engagement:** 1.7K likes, 207 RTs, 3.9K bookmarks

## Relevant Sections for SubAgent Teaching

### SubAgent Architecture for Token Optimization
The primary strategy for token optimization is designing a **subagent architecture** that delegates tasks to the cheapest sufficient model:
- **Opus** — Complex tasks, architectural decisions, security-critical code
- **Sonnet** — 90% of coding tasks (default)
- **Haiku** — Repetitive tasks, clear instructions, "worker" in multi-agent setups

Cost comparison:
- Haiku vs Opus = **5x cost difference** (best bang for buck)
- Sonnet vs Opus = 1.67x difference (less meaningful savings)

### Context & Memory Management Patterns
- **Session files:** Create `.tmp` files summarizing state. Next session loads context from file.
- **Strategic compaction:** Disable auto-compact, manually compact at logical intervals.
- **System prompt injection:** Use `--system-prompt` flag for higher-authority context injection.
- **Memory persistence hooks:** PreCompact, SessionComplete, SessionStart hooks for cross-session memory.

### Modular Codebase = Better Agent Performance
- Having files in hundreds of lines (not thousands) helps both token costs and first-try success rate
- Long files force Claude to make multiple tool calls to read, risking info loss
- Stopping and re-reading costs extra tokens
- More modular = cheaper tokens + fewer errors

### Verification Loops
- **Checkpoint-based evals:** Explicit checkpoints with criteria, must fix before proceeding
- **Continuous evals:** Run every N minutes, full test suite, report regressions immediately
- **Benchmarking:** Use git worktrees with different model assignments, compare via uniform tests

### Key Principle for DS Audience
> Token optimization is not just about cost — it's about **context quality**. A smaller, cleaner context produces better reasoning. SubAgents achieve this by isolating noisy intermediate work from the main agent's context window.
