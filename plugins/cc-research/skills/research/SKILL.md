---
name: research
description: Dispatches focused research agents. Use when the user asks to research, investigate, compare, find, or explore a topic. Handles mode selection and agent dispatch.
---

# Research

A research dispatcher that selects the right research mode and spawns a focused agent.

## Modes

| Mode | Agent | Model | When to use |
|------|-------|-------|-------------|
| **Find** | `research-find` | haiku | Single known answer. "What is X?" "How do I do Y?" |
| **Survey** | `research-survey` | haiku | Quick landscape scan. "What are my options for X?" |
| **Deep** | `research-deep` | sonnet | Build thorough understanding. "How does X really work?" |
| **Wide** | `research-wide` | sonnet | Evaluate alternatives for a decision. "What's the best approach to X?" |
| **XDeep** | `research-xdeep` | opus | Foundational understanding of complex/ambiguous topics. Cross-disciplinary synthesis. |
| **XWide** | `research-xwide` | opus | Critical decisions with many unknowns. Exhaustive option discovery + deep evaluation. |

## Dispatch Process

### Step 1: Analyze the query

Read the user's research question (passed as `$ARGUMENTS`, or from conversation context if no arguments).

Classify along two axes:
- **Depth**: Is a surface-level answer sufficient, or does the user need deep mechanistic understanding?
- **Breadth**: Is there likely one answer, or does the user need to see multiple options?

Also assess complexity:
- **Standard complexity**: Use haiku (find/survey) or sonnet (deep/wide)
- **High complexity**: Cross-disciplinary, ambiguous, conflicting sources, critical decisions, or topics where surface understanding is actively misleading → use opus (xdeep/xwide)

### Step 2: Suggest a mode

Use `AskUserQuestion` with your recommendation as the first option (append "(Recommended)" to its label). Present all 6 modes. Include a short rationale in the description of the recommended option explaining WHY you chose it.

Example: If the user asks "How does SQLite WAL mode handle concurrent writes?", recommend **Deep** because there's one topic to understand in depth.

Example: If the user asks "What Python ORM should I use for this project?", recommend **Wide** because they need to evaluate multiple options.

Example: If the user asks "What port does Redis use?", recommend **Find** because there's a single factual answer.

Example: If the user asks "What are my options for state management in React?", recommend **Survey** because they want a quick landscape before going deeper.

Example: If the user asks "Design the error handling architecture for our distributed system", recommend **XWide** because it's a critical multi-faceted decision requiring exhaustive evaluation.

Example: If the user asks "How do consensus algorithms actually achieve safety guarantees?", recommend **XDeep** because it requires deep theoretical understanding across multiple layers.

### Step 3: Dispatch

After the user confirms the mode, use the **Agent** tool to spawn the selected agent:
- Set `subagent_type` to the agent name (e.g., `research-find`)
- Pass the user's research question as the `prompt`, prefixed with "Research question: "
- Include any additional context from the conversation that would help the agent
- Set `description` to a 3-5 word summary of the research task

### Step 4: Report

When the agent returns, present its findings to the user. Do NOT editorialize or add your own commentary — the agent's output is the deliverable.

For **survey** results specifically, suggest which follow-up mode would be appropriate: "Based on these options, would you like me to go deep on one of them (Deep/XDeep) or evaluate them all in detail (Wide/XWide)?"
