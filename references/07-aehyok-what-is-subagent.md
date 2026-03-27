# Reference 7: What is SubAgent? 3-Minute Plain Language Explanation

**Source:** [@aehyok (AI少年)](https://x.com/aehyok/status/2032255002769834173) — Mar 13, 2026
**Engagement:** 158 likes, 23 RTs, 228 bookmarks
**Series:** "3-Minute Plain Language AI Terms" (Part 3, after Agent and Skill)

## The Restaurant Analogy

### Without SubAgent: One person does everything
Imagine opening a high-end restaurant by yourself. You're the boss AND the buyer, prep cook, chef, cashier, packer, and delivery driver.

Your day:
- Morning: go buy groceries
- Come back: wash and chop vegetables
- Start cooking → customer finishes eating → rush to cashier
- Just collected payment → food delivery order arrives → rush to pack
- Packed → deliver it yourself
- Come back → customer already left, food in the pan is burned, kitchen almost exploded

**The problem isn't effort — it's that one person doing too many things simultaneously inevitably leads to chaos.**

This is how many people use AI today: main agent switches between searching, writing, fact-checking, formatting — all in one conversation. As tasks grow and context accumulates, it gets confused, loses focus, drops things.

### With SubAgent: Division of labor
Smart approach = not making the boss work harder, but **decomposing work and assigning specialized employees:**

| Agent | Role |
|-------|------|
| Main Agent (you, the boss) | Overall coordination, task assignment, result verification |
| Procurement SubAgent | Finding suppliers, comparing prices, placing orders |
| Prep SubAgent | Washing, chopping, preparing ingredients |
| Cooking SubAgent | Stir-frying, controlling heat, ensuring quality |
| Cashier SubAgent | Processing payments, verifying orders, taking online orders |
| Packing SubAgent | Sorting, boxing, labeling |
| Delivery SubAgent | Timely delivery |

Each person does only their one thing. Nobody interferes with each other. (But it costs more!)

## Definition

> **SubAgent** = A child agent that specializes in handling a certain type of task.
>
> It's not a simple function or tool call. It's more like: the main agent hands a task to an **independent assistant** who completes the work in their own context, then returns the result.

Official definition: Each sub-agent has **independent context, separate prompts, specific tool permissions**, used for specific tasks. (Claude docs)

### Skills vs SubAgent (One-liner)
> - **Skill** = giving the same person better tools
> - **SubAgent** = giving the same person an additional assistant who can independently complete subtasks

## Best Scenarios for SubAgent

SubAgent is NOT suitable for all tasks. Best for tasks that are:
- **Decomposable** — can be split into independent pieces
- **Each step has clear responsibilities**
- **Intermediate processes don't need to be shared with main agent**
- **Some steps can even run in parallel**

### Content Pipeline Example
Input: a keyword → Output: a publishable article

1. **Search** — Find relevant content across platforms
2. **Filter** — Deduplicate, remove ads, pick top 5 articles
3. **Draft** — Write based on filtered material
4. **Fact-check** — Verify data, examples, statements
5. **Style unification** — Consistent tone and flow
6. **Formatting** — Standardize headings, paragraphs, lists, code blocks
7. **Visual assets** — Cover image, illustrations
8. **Human review** — De-AI the writing, check flow

**Why SubAgent works here:** If you dump all search results from 5+ platforms into one context, the agent drowns in noise from the start. With SubAgents: search worker handles the noise, writing worker gets clean input, reviewer gets clean draft.

## Pros and Cons

### Biggest Advantage: Context Isolation
- Each SubAgent handles its own intermediate mess
- Main agent only sees clean results
- No context pollution or overload

### Key Disadvantage: Cost
- More agents = more tokens = higher cost
- Information handoff needs careful design
- Coordination overhead

## One-Line Summary

> The more complex, more decomposable, and more prone to context pollution a task is, the more it belongs to SubAgent.
