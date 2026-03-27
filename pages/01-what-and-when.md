# What Are SubAgents & When to Use Them

## What is an Agent? (30-second recap)

An **Agent** is an AI that can autonomously decide what tools to use and in what order, to complete a task. Claude Code is an agent — you give it a goal, and it reasons through steps: reading files, running commands, editing code, searching the web.

The key difference from a chatbot: an agent **takes actions in a loop** (think → act → observe → repeat) until the task is done.

## What is a SubAgent?

A **SubAgent** is an agent dispatched by another agent to handle a specific subtask.

The main agent stays focused on the big picture — understanding your request, planning the approach, verifying results. The SubAgent handles one piece of the work in its own isolated context, then returns the result.

### The Restaurant Analogy

Imagine opening a restaurant where you're the **only employee**:

| Time | What you're doing |
|------|------------------|
| 7am | Buying groceries |
| 9am | Washing and chopping vegetables |
| 11am | Start cooking → customer arrives → rush to cashier |
| 11:30am | Take payment → delivery order arrives → rush to pack |
| 12pm | Deliver food → come back → food on stove is burned |

The problem isn't effort. It's that **one person doing too many things simultaneously** inevitably leads to chaos.

**With SubAgents = hiring specialized staff:**

| Role | Responsibility |
|------|---------------|
| You (owner / main agent) | Coordinate, assign tasks, verify quality |
| Procurement SubAgent | Buy ingredients, compare prices |
| Prep SubAgent | Wash, chop, prepare |
| Chef SubAgent | Cook, control quality |
| Cashier SubAgent | Handle payments, take orders |

Each person does only their one thing. Nobody interferes with each other. The owner only sees results — not intermediate mess.

### The Desk Analogy

Your agent's context is like a **work desk with a fixed size**.

- **Without SubAgents:** Every file read, every API call, every intermediate result piles onto the same desk. The desk gets cluttered. The agent can't find what it needs. Quality drops.
- **With SubAgents:** Each SubAgent has its own desk. They do their messy work there, then hand you a clean summary. Your desk stays organized.

```
Without SubAgents:                    With SubAgents:
┌─────────────────────┐              ┌──────────────┐
│ 📄📄📄📄📄📄📄📄📄│              │ 📋 Result A  │  Main Agent's
│ 📊📝📄📄📈📄📄📄📄│              │ 📋 Result B  │  desk (clean)
│ Your desk (chaos)   │              │ 📋 Result C  │
└─────────────────────┘              └──────────────┘
                                      ┌──────┐ ┌──────┐ ┌──────┐
                                      │📄📄📄│ │📄📄📄│ │📄📄📄│
                                      │📊📝📄│ │📈📝📄│ │📄📝📊│
                                      │ SA 1 │ │ SA 2 │ │ SA 3 │
                                      └──────┘ └──────┘ └──────┘
                                      SubAgent desks (messy, but isolated)
```

## How SubAgents Work

```
Main Agent receives your request
  │
  ├─ "SubAgent 1, handle the code review"
  │     └─ SubAgent 1: reads files → analyzes → writes review
  │     └─ Returns: "3 issues found: [summary]"
  │
  ├─ "SubAgent 2, write the tests"
  │     └─ SubAgent 2: reads code → writes tests → runs them
  │     └─ Returns: "12 tests written, all passing"
  │
  └─ Main Agent combines results, reports to you
```

**Critical rule:** SubAgents do **NOT** share memory with the main agent. Every piece of information must be passed explicitly in the task prompt. This is by design — isolation is the whole point.

## When to Use SubAgents

### Use SubAgents When:

| Signal | Example |
|--------|---------|
| Task is **decomposable** into independent pieces | "Review the code, then write tests, then update docs" |
| Intermediate process is **noisy/verbose** | Searching 10 files, reading API docs, processing logs |
| You **don't need** the main agent to see every step | Export scripts, data transformations, file formatting |
| Task could use a **cheaper/faster model** | Simple code generation, repetitive formatting tasks |
| Tasks can run **in parallel** | Code review + test writing + doc update simultaneously |

### Don't Use SubAgents When:

| Signal | Example |
|--------|---------|
| Task is **simple** (fewer than 3 tool calls) | "Fix this typo" — just do it directly |
| You need **tight back-and-forth** between steps | Iterative debugging where each step depends on the last |
| Main agent's **full context is required** | Decisions that need awareness of the entire conversation |
| The overhead isn't worth it | Small tasks where dispatching costs more than doing |

### DS-Specific Use Cases

| Task | Why SubAgent Helps |
|------|-------------------|
| **Code review** | Reviewer reads many files, generates verbose analysis — none of that noise needs to be in your main context |
| **Test writing** | Reads implementation, generates test code, runs tests — intermediate output is huge, you only need pass/fail + test file |
| **Data exploration** | Runs multiple queries, reads schema docs, explores distributions — you only need the summary |
| **Documentation** | Reads codebase, cross-references existing docs — you only need the final doc |
| **Codebase search/research** | Greps across hundreds of files — you only need "found in X, Y, Z" |

## The Software Architecture Parallel

If you think of agent design like software design:

| SubAgent Pattern | Software Pattern |
|-----------------|-----------------|
| SubAgent with isolated context | Microservice with its own database |
| Main agent delegating tasks | API gateway / orchestrator |
| Task prompt to SubAgent | API request with payload |
| SubAgent returning result | API response |
| Shared file system | Message queue / shared storage |

The same questions apply: when do you want a monolith (everything in one context) vs. microservices (isolated workers)? The answer is the same too: **when the cost of isolation is less than the cost of shared complexity.**

---

**Next:** [Setting Up SubAgents in Claude Code →](02-setup-guide.md)
