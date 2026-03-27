# Reference 5: Building a SubAgent from Scratch — Practical Tutorial

**Source:** [@LawrenceW_Zen (劳伦斯)](https://x.com/LawrenceW_Zen/status/2035949835124351009) — Mar 23, 2026
**Engagement:** 368 likes, 58 RTs, 882 bookmarks
**Series:** "Building Your Own Agent Team from Zero" (8 parts)

## Series Roadmap
1. **Basic Codex SubAgent dispatch** ← This article
2. Completion detection for SubAgent
3. Supporting multiple agent types (not just Codex)
4. From script to CLI tool (Python packaging)
5. Worker pool & parallel tasks
6. DAG-based workflow orchestration
7. Real-world debugging: 8 tasks, 3-layer DAG, 10 bugs
8. Turning it all into a Claude Code Skill

> **Key claim:** The entire series requires ZERO code from you. All code is written by Claude. You only provide ideas and conversation.

## The Pain Point
Claude Code is powerful but token-hungry. Many tasks don't need Opus-level intelligence. Simple tasks aren't worth burning expensive tokens on.

**Solution:** Use a cheaper model (Codex/GPT-5.4) as a SubAgent for grunt work, while Claude handles planning, understanding, and verification.

## What is a SubAgent? (Definition from this article)

> **Agent** = AI that can work autonomously. Claude Code is an Agent — you give it a task, it decides how to execute.
>
> **SubAgent** = An Agent dispatched by another Agent. In this scenario: Claude Code is the main Agent, Codex is the SubAgent.

**Key point:** You only need natural language with Claude. Claude auto-generates professional instructions for Codex. You don't need to know how to write Codex prompts.

> This is the most basic form of Agent orchestration: **one Agent commanding another Agent to work.**

## Implementation: 4 Steps

### Step 1: Project setup + tmux
- Create project directory (`agent-team/`)
- Start Claude Code *inside* tmux (required so Claude can open new panes)

### Step 2: Describe the idea to Claude
> "I want a feature: I tell you a requirement, you figure out how to describe the task, then automatically send it to Codex for execution. I don't need to write Codex prompts. Codex runs in a side terminal window where I can see its work process."

Claude proposed 3 approaches. tmux was selected.

**4 problems Claude identified upfront:**
1. Working directory synchronization
2. Special character escaping
3. Completion detection
4. Result retrieval

### Step 3: Build the basic script
Claude wrote a shell script that:
1. Opens a new tmux pane (splits terminal left/right)
2. Starts Codex CLI in the new pane
3. Sends the task text to Codex after it loads

### Step 4: Test with an example
> "Use the script to generate a todo tool in shell — add tasks, view list, mark complete, delete tasks. Store as JSON."

**Result:** Left pane = Claude conversation. Right pane = Codex working. Both visible simultaneously.

## Division of Labor
| Role | Responsibility |
|------|---------------|
| **You (human)** | Natural language requirements |
| **Claude (main agent)** | Understand requirements, generate task instructions, dispatch, verify results |
| **Codex (SubAgent)** | Execute code writing — the grunt work |

> "Write code = grunt work → give to Codex. Claude focuses on understanding requirements and verifying results."
