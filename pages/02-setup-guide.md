# Setting Up SubAgents in Claude Code

This page walks through the practical setup: how to define SubAgents, choose models, and use them effectively in your daily workflow.

## The Simplest Way: Just Ask

You don't need any configuration to use SubAgents. Claude Code can dispatch them on the fly:

```
You: "Use a subagent to review the code in src/pipeline.py"
```

Claude Code will spin up an isolated agent session, pass it the task, and return the result. This works immediately with no setup.

## Defining Reusable SubAgents

For tasks you repeat often, define SubAgents in `.claude/agents/`:

```
.claude/agents/
├── code-reviewer.md
├── test-writer.md
└── doc-generator.md
```

### Example: Code Reviewer SubAgent

```markdown
<!-- .claude/agents/code-reviewer.md -->
---
name: code-reviewer
description: Reviews code changes for correctness, design, and security
model: sonnet  # Use Sonnet for cost efficiency
---

You are a senior engineer reviewing code. Focus on:
1. Correctness — does the logic work? Edge cases?
2. Design — is it readable and maintainable?
3. Security — any vulnerabilities?

Output format:
- **Summary:** 1-2 sentence overview
- **Issues:** Bulleted list with severity (blocker/concern/suggestion)
- **Verdict:** Ship / Needs changes / Needs discussion
```

### Example: Test Writer SubAgent

```markdown
<!-- .claude/agents/test-writer.md -->
---
name: test-writer
description: Writes comprehensive tests for code changes
model: sonnet
---

You are a QA engineer writing tests. For each function:
1. Write happy path tests
2. Write edge case tests
3. Write error handling tests

Use pytest. Run the tests and fix any failures before returning.

Output format:
- **Tests written:** count
- **Tests passing:** count
- **Coverage areas:** list
```

## Model Delegation: The Cost Lever

SubAgents let you assign **different models to different tasks** based on complexity:

| Model | Cost | Best For |
|-------|------|----------|
| **Opus** | $$$ | Complex planning, architectural decisions, ambiguous requirements |
| **Sonnet** | $$ | Standard coding, code review, test writing (default for most tasks) |
| **Haiku** | $ | Repetitive tasks, clear instructions, formatting, simple generation |

Set the model in the agent definition frontmatter:

```yaml
---
model: haiku  # For simple, repetitive tasks
---
```

**Rule of thumb:** Start with Sonnet. Upgrade to Opus only when the first attempt fails or the task spans 5+ files. Downgrade to Haiku for tasks where instructions are crystal clear and repetitive.

## Parallel Execution with Worktrees

The biggest productivity unlock from the Claude Code team (Boris Cherny, creator of Claude Code):

> "Spin up 3-5 git worktrees at once, each running its own Claude session in parallel. It's the single biggest productivity unlock."

### What's a Worktree?

A git worktree is an additional working copy of your repo. Each worktree has its own branch and files, sharing the same git history. Think of it as having multiple copies of your project folder that stay in sync.

### How to Use

```bash
# Create a worktree for a subagent task
git worktree add ../my-project-review feature/code-review

# In that directory, start a Claude session
cd ../my-project-review
claude

# Back in your main directory, continue your work
cd ../my-project
claude
```

Each Claude session runs in its own context with its own conversation history. They can work on different branches simultaneously without conflicts.

## Practical Tips

### 1. Scope Each SubAgent to 4-5 Tools Max

From the Claude Architect certification material: giving an agent 18 tools degrades selection reliability. Keep SubAgents focused.

```
❌ "Here's a subagent with access to everything"
✅ "Here's a subagent for code review — it can read files and search code"
```

### 2. Always Verify SubAgent Results

SubAgent output is a report, not a guarantee. The main agent (or you) should verify:

```
You: "Use a subagent to write tests for auth.py, then verify they pass"
```

The main agent dispatches the test-writer, gets the tests back, then **runs them itself** to confirm.

### 3. Use the File System for Complex Handoffs

For tasks with large inputs or outputs, use files instead of passing everything through the prompt:

```
Instead of: "SubAgent, here's 500 lines of code to review..."
Do:         "SubAgent, review the code in src/pipeline.py and write your review to reviews/pipeline-review.md"
```

The SubAgent reads from and writes to the file system. The main agent reads the output file.

### 4. Invest in Your CLAUDE.md

Boris Cherny's tip: after every correction, end with "Update your CLAUDE.md so you don't make that mistake again." Rules in CLAUDE.md apply to SubAgents too (project-level CLAUDE.md is loaded by all agents working in that project).

### 5. Use Plan Mode for Complex Tasks

Before dispatching SubAgents, use plan mode to think through the decomposition:

```
You: "Let's plan how to refactor the data pipeline" (enter plan mode)
Claude: Here's the plan: SubAgent 1 handles X, SubAgent 2 handles Y...
You: "Looks good, execute it"
```

One Claude Code team member has one Claude write the plan, then spins up a **second Claude to review it as a staff engineer** before execution.

## Quick Reference: SubAgent Dispatch Patterns

### Sequential (one after another)
```
Main Agent → SubAgent 1 (done) → SubAgent 2 (done) → combine results
```
Use when: each step depends on the previous step's output.

### Parallel (simultaneous)
```
Main Agent → SubAgent 1 ─┐
           → SubAgent 2 ─┤→ combine results
           → SubAgent 3 ─┘
```
Use when: tasks are independent and don't share dependencies.

### Fan-Out / Fan-In
```
Main Agent → SubAgent 1 (search source A) ─┐
           → SubAgent 2 (search source B) ─┤→ Main Agent aggregates
           → SubAgent 3 (search source C) ─┘
```
Use when: you need the same type of work done across multiple targets (like Manus's wide-research pattern).

---

**Next:** [Advanced: Skills vs SubAgent & Combining Them →](03-advanced-patterns.md)
