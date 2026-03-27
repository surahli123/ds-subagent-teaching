# Reference 4: Claude Architect Exam — SubAgent-Relevant Domains

**Source:** [@hooeem (hoeem)](https://x.com/hooeem/status/2033198345045336559) — Mar 15, 2026
**Engagement:** 16K likes, 2.1K RTs, 58.9K bookmarks

## Domain 1: Agentic Architecture & Orchestration (27% of exam)

### Critical SubAgent Rules
1. **Subagents do NOT share memory with the coordinator.** They operate with isolated context. Every piece of information must be passed explicitly in the prompt.
2. **Three anti-patterns to reject:**
   - Parsing natural language to determine loop termination
   - Arbitrary iteration caps as primary stopping mechanism
   - Checking for assistant text as completion indicator
3. **When stakes are financial/security-critical:** prompt instructions alone aren't enough. Enforce tool ordering programmatically with hooks and prerequisite gates.

### What to Build to Learn
A multi-tool agent with 3-4 MCP tools, proper `stop_reason` handling, a PostToolUse hook for data format normalization, and a tool call interception hook blocking policy violations.

## Domain 2: Tool Design & MCP Integration (18%)

### Tool Design for SubAgents
- **Tool descriptions are the primary mechanism** Claude uses for tool selection. Vague/overlapping descriptions cause misrouting.
- **Scope each subagent to 4-5 tools** relevant to its role. Giving an agent 18 tools degrades selection reliability.
- **`tool_choice` options:** `"auto"` (model might return text), `"any"` (must call a tool), forced selection (must call specific tool).

## Domain 3: Claude Code Configuration & Workflows (20%)

### Plan Mode vs Direct Execution
| Use Plan Mode | Use Direct Execution |
|--------------|---------------------|
| Monolith restructuring | Single-file bug fix |
| Multi-file migration | One validation check |
| Architectural decisions | Clear, narrow scope |

### Key Configuration Concepts
- **CLAUDE.md hierarchy:** User-level → Project-level → Directory-level
- **`context: fork` in skill frontmatter:** Isolates verbose output
- **Independent review instance** catches more than self-review in same session

## Domain 5: Context Management & Reliability (15%)

### Context Management for SubAgents
- **Progressive summarization kills transactional data.** Fix: persistent "case facts" block with extracted amounts/dates/order numbers — never summarized, included in every prompt.
- **"Lost in the middle" effect:** Models miss findings buried in long inputs. Place key summaries at the beginning.
- **Error propagation:** Return structured context (failure type, attempted query, partial results, alternatives). Anti-pattern: silently suppress errors or kill entire workflow on single failures.

### SubAgent Error Handling Pattern
Build a coordinator with two subagents. Simulate a timeout. Verify the coordinator gets structured error context and proceeds with partial results. Test with conflicting sources.
