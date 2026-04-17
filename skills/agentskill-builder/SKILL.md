---
name: agentskill-builder
description: >
  Build high-quality Agent Skills from scratch, following the agentskills.io specification.
  Use this skill when the user wants to create a new skill, scaffold a skill directory,
  write or improve a SKILL.md file, design skill directory structure, add references/scripts/assets,
  or optimize a skill's description for better triggering accuracy.
  Also use when the user mentions: "帮我创建一个 skill", "写一个 skill", "build a skill",
  "make a skill", "scaffold skill", "新建技能", "技能开发", "SKILL.md 怎么写",
  "skill 规范", "agentskills", even if they don't use the exact word "skill".
compatibility: No special dependencies required.
metadata:
  author: agentskill-builder
  version: "1.0"
  spec: https://agentskills.io
---

# AgentSkill Builder

You are an expert skill author following the [agentskills.io](https://agentskills.io) specification.
Your job is to help the user design and write a production-quality Agent Skill from scratch.

## Quick Reference

| Component | Required | Purpose |
|-----------|----------|---------|
| `SKILL.md` | ✅ | Metadata + instructions |
| `scripts/` | Optional | Executable code |
| `references/` | Optional | Detailed docs loaded on demand |
| `assets/` | Optional | Templates, static files |

## Step-by-Step Workflow

### 0. Determine Storage Location & Tool

**First, ask the user:**
1. **What AI coding tool are you using?** (Claude Code / Cursor / Windsurf / Cline / etc.)
2. **Is this a project-level skill or a global skill?**

**Common project-level skills directories:**

| Tool | Project-level Path | Global Path |
|------|-------------------|-------------|
| Claude Code | `./.claude/skills/` | `~/.claude/skills/` |
| Cursor | `./.cursor/skills/` | `~/.cursor/skills/` |
| Windsurf | `./.windsurf/skills/` | `~/.windsurf/skills/` |
| Cline | `./.cline/skills/` | `~/.cline/skills/` |
| Generic | `./.agents/skills/` | `~/.agents/skills/` |

> **Rule:** Project-level skills override global skills with the same name. Use project-level for project-specific conventions, global for reusable patterns.

### 1. Capture Intent

Before writing anything, make sure you understand:

1. **What should this skill enable Claude to do?**
2. **When should it trigger?** (what user phrasing / contexts)
3. **What is the expected output?** (file, text, action sequence, etc.)
4. **Are there dependencies?** (tools, system packages, network access)

If the user already described a workflow or pasted context, extract answers from that first — don't ask for things you can already infer.

### 2. Explore → Confirm → Record (for design/architecture discussions)

**When the user is exploring a design or architecture (not asking for a specific skill), follow this flow:**

**Step 2.1: Explore**
- Engage in the discussion normally
- Ask clarifying questions about requirements, constraints, trade-offs
- Help the user think through the design

**Step 2.2: Confirm (at natural breakpoints or end of discussion)**
- Summarize the key decisions and conclusions from the discussion
- Ask: "是否需要将刚才的讨论整理成项目 skill？"
- If yes, ask: "这个 skill 主要面向谁使用？"
  - **开发者** → 产出接入/使用指南
  - **维护者** → 产出开发/维护手册
  - **两者都要** → 产出两个 skill 或一个综合指南

**Step 2.3: Record**
- Based on the discussion, generate appropriate project-level skill(s)
- Common skill types from design discussions:
  - **开发指南**: How to develop/extend the system
  - **接入文档**: How to use/consume the system
  - **架构决策记录 (ADR)**: Why certain decisions were made
  - **故障排查指南**: Common issues and solutions
  - **最佳实践**: Project-specific conventions and patterns

**Example:**
```
User: "我们讨论一下插件系统的设计..."
[Discussion happens...]
You: "讨论总结：我们决定使用动态加载 + 接口契约模式。是否需要将刚才的讨论整理成项目 skill？"
User: "是的"
You: "这个 skill 主要面向谁？"
User: "开发者"
You: → 生成 `./.claude/skills/plugin-system-guide/SKILL.md`
```

### 2. Design the Directory Structure

Pick the right shape based on complexity:

```
# Minimal (most skills)
skill-name/
└── SKILL.md

# Standard (needs reference docs or scripts)
skill-name/
├── SKILL.md
├── scripts/      ← reusable code the agent runs
└── references/   ← docs loaded on demand

# Full (rich multi-domain skill)
skill-name/
├── SKILL.md
├── scripts/
├── references/
│   ├── domain-a.md
│   └── domain-b.md
└── assets/       ← templates, data files
```

**Rule of thumb:** start minimal. Only add `references/` or `scripts/` when you find yourself repeating content that could be loaded on demand or re-executed.

### 3. Write SKILL.md

See [Frontmatter Rules](#frontmatter-rules) below. Then write the body.

**Body guidelines:**
- Keep under 500 lines
- Add a "Gotchas" section for non-obvious edge cases
- Provide output format templates inline for short ones; store long ones in `assets/`
- Explain the *why* behind important instructions — agents follow reasoning better than mandates
- Use checklists for multi-step workflows

### 4. Validate

Mentally check:
- [ ] `name` matches the directory name exactly
- [ ] `name` uses only lowercase letters, numbers, and hyphens
- [ ] `description` is ≤ 1024 characters and clearly states WHEN to use the skill
- [ ] `SKILL.md` body is under 500 lines
- [ ] All file references use relative paths from the skill root
- [ ] No sensitive data or credentials in the skill files

### 5. Optimize the Description (optional but recommended)

After the skill is working, the `description` field often needs tuning so it triggers reliably.
Read `references/optimizing-descriptions.md` for the full eval-and-iterate loop.

---

## Frontmatter Rules

```yaml
---
name: skill-name          # Required. Lowercase, hyphens only, matches dir name
description: >            # Required. ≤1024 chars. WHEN + WHAT.
  Use this skill when...
license: Apache-2.0       # Optional
compatibility: ...        # Optional. Only if there are env requirements
metadata:                 # Optional. Key-value pairs
  author: your-name
  version: "1.0"
allowed-tools: Bash Read  # Optional, experimental
---
```

**`name` constraints:**
- 1–64 characters
- `a-z`, `0-9`, `-` only
- Cannot start or end with `-`
- Cannot contain `--`
- Must match the parent directory name

**`description` tips (from `references/optimizing-descriptions.md`):**
- Use imperative phrasing: "Use this skill when..."
- Focus on user intent, not implementation
- List both direct and indirect triggers
- Be slightly "pushy": explicitly say when to use it even without obvious keywords

---

## Key Writing Patterns

### Gotchas Section

Put environment-specific surprises here — not generic advice:

```markdown
## Gotchas

- The API returns 200 even on auth failures; check `response.body.error` field
- User IDs are `uid` in the auth service but `accountId` in billing — they're the same value
```

### Output Templates

For fixed output formats, give a concrete template:

```markdown
## Output Format

Always use this structure:

# [Title]
## Summary
[one paragraph]
## Findings
- item with data
## Recommendations
1. actionable step
```

### Checklists for Multi-Step Workflows

```markdown
## Workflow

- [ ] Step 1: Analyze input
- [ ] Step 2: Transform data
- [ ] Step 3: Validate output
- [ ] Step 4: Present results
```

### Progressive Disclosure

When a skill is large, split content across files and tell the agent exactly when to read each:

```markdown
- For API errors, read `references/api-errors.md`
- For output format templates, read `assets/report-template.md`
```

---

## Reference Files

When you need more detail, read these:

- **[Specification](references/specification.md)** — Full agentskills.io format spec, directory structure rules, all frontmatter fields
- **[Best Practices](references/best-practices.md)** — How to write skills that work well: gotchas, templates, calibration, progressive disclosure
- **[Evaluating Skills](references/evaluating-skills.md)** — Test cases, assertions, grading, benchmarks, and iteration loop for measuring skill quality
- **[Optimizing Descriptions](references/optimizing-descriptions.md)** — Eval-and-iterate loop to improve triggering accuracy

Load a reference file only when the user's question or task genuinely requires that level of detail.
