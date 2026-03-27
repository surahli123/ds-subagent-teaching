# Reference 8: Tips from the Claude Code Team (by Boris Cherny, Creator of Claude Code)

**Source:** [@bcherny (Boris Cherny)](https://x.com/bcherny/status/2017742755737555434) — Jan 31, 2026
**Engagement:** 50.9K likes, 5.9K RTs, 104K bookmarks, 9M views

## Tips (SubAgent-Relevant Excerpts)

### Tip 1: Do More in Parallel (Biggest Productivity Unlock)
- Spin up **3-5 git worktrees** at once, each running its own Claude session in parallel
- Single biggest productivity unlock from the team
- Some name worktrees and set up shell aliases (`za`, `zb`, `zc`) for one-keystroke hopping
- Others have a dedicated "analysis" worktree that's only for reading logs and running BigQuery

> **Connection to SubAgents:** Worktrees are the infrastructure layer that makes parallel subagent execution possible. Each worktree = isolated workspace = no conflicts.

### Tip 2: Start Every Complex Task in Plan Mode
- Pour energy into the plan so Claude can 1-shot the implementation
- One person has one Claude write the plan, then spins up a **second Claude to review it as a staff engineer**
- The moment something goes sideways: switch back to plan mode and re-plan. Don't keep pushing.
- Use plan mode for verification steps too, not just for the build

> **Connection to SubAgents:** "One Claude writes, another reviews" is subagent thinking applied to planning.

### Tip 3: Invest in CLAUDE.md
- After every correction: "Update your CLAUDE.md so you don't make that mistake again"
- Claude is eerily good at writing rules for itself
- Ruthlessly edit over time until mistake rate measurably drops
- One engineer maintains a notes directory per task/project, updated after every PR

### Tip 4: Create Reusable Skills
- If you do something more than once a day → turn it into a skill or command
- Build a `/techdebt` slash command, run at end of every session
- Set up a command that syncs 7 days of Slack/GDrive/Asana/GitHub into one context dump
- Build analytics-engineer-style agents that write dbt models, review code, test changes

> **Connection to SubAgents:** Skills are the "what to do" instructions. SubAgents are the "who does it" workers. Skills loaded into a subagent = specialized worker with domain knowledge.

### Tip 5: Claude Fixes Most Bugs by Itself
- Enable Slack MCP → paste bug thread → say "fix" → zero context switching
- Or: "Go fix the failing CI tests" — don't micromanage how.

> **Connection to SubAgents:** Bug-fixing is a perfect SubAgent task — isolated, clear success criteria, doesn't need main context.
