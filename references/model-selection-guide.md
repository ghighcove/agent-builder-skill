# Model Selection Guide

Concrete, scored framework for selecting the optimal Claude model for each agent. Use this guide during Phase 5 (Model Optimization) of the agent-builder workflow.

## Available Models

| Model | Relative Cost | Strengths | Best For |
|-------|--------------|-----------|----------|
| `haiku` | 1x (baseline) | Fast, cheap, good for simple tasks | Triage, classification, formatting, routing |
| `sonnet` | ~5x | Balanced speed/quality, strong coding | Most development tasks, code gen, standard analysis |
| `opus` | ~15x | Deepest reasoning, best quality | Complex synthesis, security-critical, cross-domain |
| `inherit` | 0x (parent's) | No overhead, follows user's choice | Simple tasks, formatting, pass-through |

Cost ratios are approximate and for budgeting purposes. Actual costs vary by input/output token counts.

## 5-Dimension Scoring Framework

Score each agent across these 5 dimensions on a 1-5 scale:

### Dimension 1: Reasoning Depth

How complex is the reasoning the agent must perform?

| Score | Description | Examples |
|-------|-------------|---------|
| 1 | Template fill / pattern match | Commit message formatting, file renaming |
| 2 | Simple conditional logic | Triage routing, basic classification |
| 3 | Multi-step analysis | Code review, test generation |
| 4 | Complex reasoning chains | Architecture analysis, refactoring planning |
| 5 | Deep synthesis across domains | Security audit with business logic, cross-system design |

### Dimension 2: Domain Complexity

How specialized is the knowledge required?

| Score | Description | Examples |
|-------|-------------|---------|
| 1 | General knowledge only | Grammar checking, formatting |
| 2 | Single-domain basics | Basic code linting, markdown formatting |
| 3 | Single-domain expertise | Language-specific best practices, framework patterns |
| 4 | Multi-domain expertise | Full-stack analysis, DevOps + security |
| 5 | Expert cross-domain synthesis | Regulatory compliance + code + architecture |

### Dimension 3: Output Quality Sensitivity

How bad are errors in the agent's output?

| Score | Description | Examples |
|-------|-------------|---------|
| 1 | Binary pass/fail, easily caught | Syntax checking, format validation |
| 2 | Minor annoyance if wrong | Documentation drafts, commit messages |
| 3 | Moderate impact, recoverable | Code suggestions (reviewed before merge) |
| 4 | Significant impact, hard to catch | Test generation (false confidence), API design |
| 5 | Major consequences | Security analysis, data migration, production configs |

### Dimension 4: Speed Priority

How fast must the agent respond?

| Score | Description | Examples |
|-------|-------------|---------|
| 1 | Batch/offline, no time pressure | Nightly code audit, scheduled reports |
| 2 | Background, not blocking user | Post-commit analysis, async review |
| 3 | Standard interactive | On-demand code review, test generation |
| 4 | Fast feedback expected | Pre-commit hooks, inline suggestions |
| 5 | Every-keystroke / real-time | Autocomplete, live validation |

### Dimension 5: Cost Sensitivity

How constrained is the budget?

| Score | Description | Examples |
|-------|-------------|---------|
| 1 | Enterprise / unlimited budget | Large team, cost is not a concern |
| 2 | Team with healthy budget | Pro team, some cost awareness |
| 3 | Pro individual | Personal pro account, moderate budget |
| 4 | Budget-conscious | Limited monthly spend, every dollar matters |
| 5 | Free/experimental | Testing, prototyping, learning |

## Weighted Decision Matrix

Calculate the model recommendation score:

```
Score = (Reasoning × 2) + (Complexity × 2) + (Quality × 2) + (Speed × -1) + (Cost × -1)
```

**Positive weights** (×2): Reasoning, Complexity, Quality — higher values push toward more capable models.
**Negative weights** (×-1): Speed, Cost — higher values push toward faster/cheaper models.

**Score ranges:**

| Score Range | Model | Rationale |
|-------------|-------|-----------|
| >= 18 | `opus` | Complex enough to justify the cost |
| 10 - 17 | `sonnet` | Balanced: good quality without premium cost |
| 5 - 9 | `haiku` | Simple enough that speed/cost wins |
| < 5 | `inherit` | Trivial task, use whatever the user already chose |

**Score range:** Theoretical minimum = -4 (all 1s except Speed/Cost at 5), theoretical maximum = 28 (all 5s except Speed/Cost at 1).

## Override Rules

After computing the base score, apply these overrides:

### Upgrade One Tier
- **Security-critical tasks**: Any agent handling authentication, authorization, secrets, or vulnerability analysis upgrades one tier (e.g., sonnet -> opus)
- **Regulatory/compliance**: Agents making decisions with legal or compliance implications
- **Data integrity**: Agents that modify production data or configurations

### Downgrade One Tier
- **Frequently-triggered agents**: Agents invoked >10 times per session (cost adds up)
- **Human-reviewed output**: If every output is manually reviewed before action, lower tier is acceptable
- **Retry-safe tasks**: If failures are cheap to retry (e.g., reformatting)

### No Override
- If an upgrade would exceed `opus`, stay at `opus`
- If a downgrade would go below `inherit`, stay at `inherit`

## Multi-Agent Workflow Cost Estimation

For workflows with multiple agents, estimate total cost to ensure it fits the user's budget.

### Step 1: Estimate Invocations Per Session

For each agent in the workflow, estimate how many times it will be invoked in a typical session:

| Agent Role | Typical Invocations |
|-----------|-------------------|
| Triage/router | 1x per user request |
| Primary worker | 1x per request |
| Specialist (fan-out) | 0.3-0.5x per request (not always needed) |
| Validator/checker | 1x per primary output |
| Aggregator/reporter | 1x per workflow run |

### Step 2: Calculate Cost Units

For each agent:
```
Agent Cost = model_cost_ratio × estimated_invocations
```

Sum all agents for total workflow cost per session:
```
Total Workflow Cost = sum of all Agent Costs
```

### Step 3: Compare Against Budget Tiers

| Budget Tier | Monthly Budget | Recommended Max Cost Units/Session | Guidance |
|-------------|---------------|-----------------------------------|----------|
| Free/Low | < $10/mo | 10-15 units | Prefer haiku + inherit. Reserve sonnet for 1-2 critical agents. Avoid opus. |
| Pro | $20-50/mo | 30-50 units | Sonnet as default. Opus for 1-2 complex agents. Haiku for triage. |
| Team | $50-200/mo | 80-120 units | Opus where quality matters most. Sonnet elsewhere. Haiku for high-frequency. |
| Enterprise | $200+/mo | 150+ units | Opus for critical paths. Sonnet for standard work. Cost is secondary to quality. |

### Step 4: Downgrade if Over Budget

When total workflow cost exceeds the user's budget tier:

1. **Identify candidates**: Sort agents by Output Quality Sensitivity score (ascending). Agents with the lowest sensitivity downgrade first — their errors are least consequential.
2. **Downgrade one tier**: Move the lowest-sensitivity agent down one model tier.
3. **Recalculate**: Recompute total cost.
4. **Repeat** until total cost fits within budget.
5. **Report savings**: Show the user what changed and estimated savings.

**Savings by downgrade:**
- opus -> sonnet: ~67% savings on that agent
- sonnet -> haiku: ~80% savings on that agent
- haiku -> inherit: ~100% savings on that agent (uses parent model)

## Worked Examples

### Example 1: Code Simplifier Agent (Expected: opus)

An agent that analyzes complex code and proposes simplified alternatives while preserving behavior.

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Reasoning Depth | 5 | Must understand complex code and design simpler equivalents |
| Domain Complexity | 4 | Deep language expertise + design patterns |
| Output Quality Sensitivity | 4 | Incorrect simplification could change behavior |
| Speed Priority | 2 | On-demand, not time-critical |
| Cost Sensitivity | 3 | Pro user |

```
Score = (5×2) + (4×2) + (4×2) + (2×-1) + (3×-1) = 10 + 8 + 8 - 2 - 3 = 21
```

**Result: 21 >= 18 -> opus** (correct)

### Example 2: Agent SDK Verifier (Expected: sonnet)

An agent that validates TypeScript agent SDK code against best practices and schema conformance.

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Reasoning Depth | 3 | Multi-step validation against known rules |
| Domain Complexity | 3 | TypeScript + SDK-specific patterns |
| Output Quality Sensitivity | 3 | Errors caught in dev, moderate impact |
| Speed Priority | 3 | Standard interactive |
| Cost Sensitivity | 3 | Pro user |

```
Score = (3×2) + (3×2) + (3×2) + (3×-1) + (3×-1) = 6 + 6 + 6 - 3 - 3 = 12
```

**Result: 12, range 10-17 -> sonnet** (correct)

### Example 3: Commit Message Formatter (Expected: inherit)

An agent that formats commit messages according to conventional commits spec.

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Reasoning Depth | 1 | Template fill based on clear rules |
| Domain Complexity | 1 | Single, well-documented convention |
| Output Quality Sensitivity | 1 | Easily noticed and fixed |
| Speed Priority | 4 | Pre-commit, needs to be fast |
| Cost Sensitivity | 4 | Runs frequently, budget matters |

```
Score = (1×2) + (1×2) + (1×2) + (4×-1) + (4×-1) = 2 + 2 + 2 - 4 - 4 = -2
```

**Result: -2 < 5 -> inherit** (correct)

### Example 4: Multi-Agent PR Review Pipeline

A workflow with three agents that review pull requests.

**Agent A: PR Triage (haiku)**

Routes PRs to appropriate reviewer based on file types and change size.

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Reasoning | 2 | Simple classification |
| Complexity | 2 | File type + size heuristics |
| Quality | 2 | Misrouting is minor, reviewed anyway |
| Speed | 4 | Should be fast to not block workflow |
| Cost | 3 | Runs on every PR |

```
Score = (2×2) + (2×2) + (2×2) + (4×-1) + (3×-1) = 4 + 4 + 4 - 4 - 3 = 5
```
**Result: 5, range 5-9 -> haiku** (correct)

**Agent B: Code Reviewer (sonnet)**

Performs standard code review on non-security files.

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Reasoning | 3 | Multi-step code analysis |
| Complexity | 3 | Language-specific expertise |
| Quality | 3 | Issues reviewed before merge |
| Speed | 3 | Standard interactive |
| Cost | 3 | Pro user |

```
Score = (3×2) + (3×2) + (3×2) + (3×-1) + (3×-1) = 6 + 6 + 6 - 3 - 3 = 12
```
**Result: 12, range 10-17 -> sonnet** (correct)

**Agent C: Security Reviewer (opus)**

Deep security analysis on auth, crypto, and data-handling code.

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Reasoning | 5 | Complex vulnerability analysis |
| Complexity | 4 | Security + application logic |
| Quality | 5 | Missed vulnerabilities have major consequences |
| Speed | 2 | Thorough analysis takes time |
| Cost | 2 | Worth the cost for security |

```
Score = (5×2) + (4×2) + (5×2) + (2×-1) + (2×-1) = 10 + 8 + 10 - 2 - 2 = 24
```
**Result: 24 >= 18 -> opus** (correct, plus security override would also upgrade)

**Workflow Cost Estimation (Pro tier, ~$30/mo budget):**

| Agent | Model | Cost Ratio | Est. Invocations | Cost Units |
|-------|-------|-----------|------------------|------------|
| PR Triage | haiku | 1x | 1.0 | 1.0 |
| Code Reviewer | sonnet | 5x | 1.0 | 5.0 |
| Security Reviewer | opus | 15x | 0.3 | 4.5 |
| **Total** | | | | **10.5** |

At 10.5 cost units per PR review session, this fits comfortably within the Pro tier budget (recommended max: 30-50 units/session).

**If budget were tighter** (Free tier, max 10-15 units): The security reviewer (opus, quality score=5) should NOT be downgraded. Instead, downgrade the code reviewer (quality score=3) from sonnet to haiku: 1.0 + 1.0 + 4.5 = 6.5 units — fits within Free tier. Trade-off: code review quality decreases but security analysis stays strong.
