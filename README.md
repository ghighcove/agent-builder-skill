# agent-builder

A Claude Code skill that designs and generates production-ready agents from user requirements, supporting documents, and domain knowledge. Supports single agents and multi-agent workflows with model optimization and cost-aware budgeting.

## What It Does

- Gathers agent requirements through structured intake questions
- Accepts supporting documents (PDFs, markdown, URLs) to build domain expertise into agents
- Designs agent configurations with proper frontmatter, system prompts, and triggering examples
- Scores each agent across 5 dimensions to recommend the optimal model (haiku/sonnet/opus/inherit)
- For multi-agent workflows: estimates total cost, compares against budget, recommends downgrades if needed
- Validates generated agents against the full schema before deployment
- Places files in the correct directory with testing instructions

## Installation

Copy the `agent-builder` directory into your Claude Code skills folder:

```
~/.claude/skills/agent-builder/
```

The directory structure should be:

```
~/.claude/skills/agent-builder/
├── SKILL.md
├── README.md
└── references/
    ├── agent-schema.md
    └── model-selection-guide.md
```

Claude Code will auto-discover the skill on next session start.

## Usage

Invoke the skill by saying any of:

- `/agent-builder`
- "Build me an agent that reviews code"
- "Create an agent from this prompt"
- "Design a multi-agent workflow"
- "Make me an agent from these docs"
- "Optimize agent models for my budget"

## 8-Phase Workflow

1. **Intake** — Gather requirements, supporting docs, trigger behavior, tools needed
2. **Budget Discovery** — API tier, monthly ceiling, cost vs quality priority
3. **Research** — Read supporting docs, web search for domain patterns, load agent schema
4. **Design** — Draft identifiers, descriptions, system prompts, colors, tools; present for review
5. **Model Optimization** — Score 5 dimensions, compute weighted recommendation, estimate workflow cost
6. **Generate** — Write complete agent `.md` files with domain knowledge baked in
7. **Validate** — Check all fields against schema, verify system prompt structure
8. **Deploy** — Place files, provide testing instructions, show workflow diagrams

## Model Optimization

Each agent is scored across 5 dimensions (1-5 scale):

| Dimension | Low (1) | High (5) |
|-----------|---------|----------|
| Reasoning Depth | Template fill | Complex synthesis |
| Domain Complexity | General knowledge | Expert cross-domain |
| Output Quality Sensitivity | Binary pass/fail | Major consequences |
| Speed Priority | Batch/offline | Real-time |
| Cost Sensitivity | Enterprise | Free/experimental |

Weighted formula: `Score = (R*2) + (C*2) + (Q*2) + (S*-1) + ($*-1)`

| Score | Model |
|-------|-------|
| >= 18 | opus |
| 10-17 | sonnet |
| 5-9 | haiku |
| < 5 | inherit |

For multi-agent workflows, total cost is estimated using relative ratios (haiku=1x, sonnet=5x, opus=15x) and compared against the user's budget tier.

## License

MIT
