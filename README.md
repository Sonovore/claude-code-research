# claude-code-research

Tiered research agents for [Claude Code](https://claude.com/claude-code), packaged
as a single-plugin marketplace. The `research` skill is a **dispatcher**: it reads
your question, classifies it by depth and breadth, recommends a mode, and spawns a
focused research agent at the matching model tier — so you don't pay opus prices
for a one-line fact, or get a haiku skim when you need real synthesis.

## Modes

| Mode | Agent | Model | When to use |
|------|-------|-------|-------------|
| **Find** | `research-find` | haiku | Single known answer. "What port does Redis use?" |
| **Survey** | `research-survey` | haiku | Quick landscape scan. "What are my options for X?" |
| **Deep** | `research-deep` | sonnet | Thorough understanding. "How does X really work?" |
| **Wide** | `research-wide` | sonnet | Evaluate alternatives for a decision. "Best approach to X?" |
| **XDeep** | `research-xdeep` | opus | Foundational understanding of complex/ambiguous topics; cross-disciplinary synthesis. |
| **XWide** | `research-xwide` | opus | Critical decisions with many unknowns; exhaustive option discovery + deep evaluation. |

## How it works

1. **Analyze** — classify the query along depth (surface vs. mechanistic) and
   breadth (one answer vs. many options), and assess complexity.
2. **Suggest** — recommend a mode (with rationale) and let you confirm.
3. **Dispatch** — spawn the matching agent with your question + relevant context.
4. **Report** — present the agent's findings as the deliverable. For surveys, it
   suggests the right follow-up mode to go deeper.

## Install

```text
/plugin marketplace add Sonovore/claude-code-research
/plugin install cc-research@claude-code-research
```

Then restart Claude Code. The skill activates when you ask Claude to research,
investigate, compare, find, or explore a topic — or invoke it directly with a
question: `/cc-research:research how does SQLite WAL mode handle concurrent writes?`

## What's inside

```
plugins/cc-research/
├── skills/research/SKILL.md     the dispatcher (mode selection + agent spawn)
└── agents/                      find · survey · deep · wide · xdeep · xwide
```

## License

MIT — see [LICENSE](LICENSE).
