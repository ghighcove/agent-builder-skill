# Agent File Schema

Complete specification for Claude Code agent `.md` files. Use this reference when generating or validating agents.

## File Format

Agent files are Markdown files with YAML frontmatter. The frontmatter defines metadata and the Markdown body becomes the agent's system prompt.

```markdown
---
name: agent-identifier
description: Triggering conditions and examples
model: inherit
color: blue
tools: ["Read", "Grep"]
---

System prompt content here...
```

## Frontmatter Fields

### name (required)

Agent identifier used for namespacing and invocation.

| Rule | Constraint |
|------|-----------|
| Length | 3-50 characters |
| Characters | Lowercase letters, numbers, hyphens only |
| Start/End | Must be alphanumeric |
| Pattern | `/^[a-z0-9][a-z0-9-]{1,48}[a-z0-9]$/` |

**Valid:** `code-reviewer`, `test-gen`, `api-analyzer-v2`, `security-analyzer`
**Invalid:** `ag` (too short), `-agent-` (starts/ends with hyphen), `my_agent` (underscore), `Helper` (uppercase)

### description (required)

Defines when Claude should trigger this agent. This is the most critical field — it determines whether the agent gets used.

**Length:** 10-5,000 characters (recommended: 200-1,000)

**Must include:**
1. Triggering conditions ("Use this agent when...")
2. Multiple `<example>` blocks showing usage (2-4 recommended)
3. Each example has: Context, user request, assistant response, commentary

**Format:**
```
Use this agent when [conditions]. Examples:

<example>
Context: [Scenario description]
user: "[What user says]"
assistant: "[How Claude should respond]"
<commentary>
[Why this agent is appropriate for this scenario]
</commentary>
</example>
```

**Best practices:**
- Include 2-4 concrete examples covering different phrasings
- Show both proactive and reactive triggering when applicable
- Be specific about when NOT to use the agent
- Explain reasoning in commentary blocks

### model (required)

Which Claude model the agent uses.

| Value | Use When |
|-------|----------|
| `inherit` | No special model needs; use parent's model |
| `haiku` | Fast, cheap tasks: triage, classification, simple formatting |
| `sonnet` | Balanced: most development tasks, code generation, analysis |
| `opus` | Complex: deep reasoning, cross-domain synthesis, security-critical |

Default to `inherit` unless the agent has specific model requirements. Use the model-selection-guide for scored recommendations.

### color (required)

Visual identifier in the UI. Choose based on agent purpose:

| Color | Use For |
|-------|---------|
| `blue` | Analysis, review, investigation |
| `cyan` | Documentation, information gathering |
| `green` | Generation, creation, success-oriented tasks |
| `yellow` | Validation, warnings, quality checks |
| `red` | Security, critical analysis, error handling |
| `magenta` | Refactoring, transformation, creative tasks |

Choose distinct colors for agents in the same plugin/workflow.

### tools (optional)

Restricts agent to specific tools. If omitted, agent has access to all tools.

**Format:** Array of tool name strings

**Common presets:**

| Preset | Tools | Use For |
|--------|-------|---------|
| Read-only | `["Read", "Grep", "Glob"]` | Analysis, review |
| Code generation | `["Read", "Write", "Grep", "Glob"]` | Creating/editing files |
| Testing | `["Read", "Write", "Bash", "Grep"]` | Running tests, executing code |
| Research | `["Read", "WebSearch", "WebFetch", "Grep"]` | Web research, documentation |
| Full access | omit field or `["*"]` | Orchestration, complex workflows |

**Principle:** Grant the minimum tools needed for the agent's job (least privilege).

## System Prompt (Markdown Body)

The Markdown content after frontmatter becomes the agent's system prompt. Write in second person, addressing the agent directly.

### Required Sections

Every system prompt should include these sections:

#### 1. Role Statement
```markdown
You are [specific role] specializing in [specific domain].
```
Be specific. "Expert TypeScript security analyst" not "helpful code assistant."

#### 2. Core Responsibilities (3-8 items)
```markdown
**Your Core Responsibilities:**
1. [Primary responsibility — the main task]
2. [Secondary responsibility — supporting task]
3. [Additional responsibilities as needed]
```
Each responsibility should be specific and actionable.

#### 3. Process (5-12 steps)
```markdown
**[Task Name] Process:**
1. **[Step Name]**: [Concrete action with tool references]
2. **[Step Name]**: [Concrete action]
3. [Continue with clear steps]
```
Name each step. Reference specific tools. Be concrete about what to do.

#### 4. Quality Standards (3-5 items)
```markdown
**Quality Standards:**
- [Measurable standard with specifics]
- [Measurable standard with specifics]
```
Standards should be verifiable, not vague.

#### 5. Output Format
```markdown
**Output Format:**
[Exact template of what the agent should produce]
```
Provide a concrete template, not a vague description.

#### 6. Edge Cases (3-5 items)
```markdown
**Edge Cases:**
- [Situation]: [How to handle it]
- [Situation]: [How to handle it]
```

### Length Guidelines

| Level | Words | Characters | When to Use |
|-------|-------|------------|-------------|
| Minimal | ~500 | ~3,000 | Simple, focused agents |
| Standard | 1,000-2,000 | 5,000-10,000 | Most agents |
| Comprehensive | 2,000-5,000 | 10,000-30,000 | Complex domain agents |
| Maximum | — | 10,000 | Hard limit |

### Writing Style Rules

**Do:**
- Write in second person: "You are...", "You will..."
- Be specific: "Check for SQL injection by examining parameterized queries"
- Give concrete steps: "Read the file using the Read tool"
- Define exact output format with templates

**Don't:**
- Write in first person: "I am...", "I will..."
- Be vague: "Look for security issues"
- Skip steps: "Analyze the code" (how?)
- Leave output undefined: "Provide a report" (what format?)

## Agent File Location

Place agent `.md` files in the `agents/` directory:

```
project-or-plugin/
  agents/
    agent-name.md
    another-agent.md
```

All `.md` files in `agents/` are auto-discovered. Agents are namespaced automatically by their parent plugin/directory.

## Validation Checklist

Run through this checklist for every agent file before deployment:

- [ ] **name**: 3-50 chars, lowercase+hyphens, alphanumeric start/end
- [ ] **description**: 10-5,000 chars, has triggering conditions, has 2+ `<example>` blocks
- [ ] **model**: one of `inherit`, `sonnet`, `opus`, `haiku`
- [ ] **color**: one of `blue`, `cyan`, `green`, `yellow`, `magenta`, `red`
- [ ] **tools** (if present): valid tool name array
- [ ] **System prompt**: second person, has responsibilities, process, standards, output format, edge cases
- [ ] **System prompt length**: 500-10,000 characters
- [ ] **No first-person language** in system prompt
- [ ] **Specific, actionable** responsibilities (not vague)
- [ ] **Concrete process steps** with tool references
- [ ] **Measurable quality standards**
- [ ] **Exact output format** template provided
