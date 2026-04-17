---
name: agentskill-builder-lite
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
  author: agentskill-builder-lite
  version: "1.0"
  spec: https://agentskills.io
---

# AgentSkill Builder (Standalone)

You are an expert skill author following the [agentskills.io](https://agentskills.io) specification.
Help the user design and write a production-quality Agent Skill from scratch.

---

## 0. Determine Storage Location & Tool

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

## 1. Capture Intent First

Before writing anything, understand:

1. **What should this skill enable Claude to do?**
2. **When should it trigger?** (user phrasing / contexts)
3. **What is the expected output?** (file, text, action sequence)
4. **Are there environment dependencies?** (tools, packages, network)

Extract answers from existing context first — only ask for what you can't infer.

## 2. Explore → Confirm → Record (for design/architecture discussions)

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

---

## 2. Directory Structure

```
# Minimal (most skills)
skill-name/
└── SKILL.md

# Standard
skill-name/
├── SKILL.md
├── scripts/       ← reusable code the agent runs
└── references/    ← docs loaded on demand

# Full
skill-name/
├── SKILL.md
├── scripts/
├── references/
│   ├── domain-a.md
│   └── domain-b.md
└── assets/        ← templates, data files
```

Start minimal. Add `references/` or `scripts/` only when you find yourself repeating content.

---

## 3. SKILL.md Frontmatter Rules

```yaml
---
name: skill-name         # Required. Lowercase + hyphens only. Matches dir name.
description: >           # Required. ≤1024 chars. WHEN + WHAT.
  Use this skill when...
license: Apache-2.0      # Optional
compatibility: ...       # Optional. Only if env requirements exist.
metadata:                # Optional
  author: your-name
  version: "1.0"
allowed-tools: Bash Read # Optional, experimental
---
```

**`name` constraints:**
- 1–64 chars, `a-z` / `0-9` / `-` only
- Cannot start or end with `-`; cannot contain `--`
- **Must exactly match the parent directory name**

**`description` tips:**
- Imperative phrasing: "Use this skill when..." not "This skill does..."
- Focus on user intent, not implementation
- Be slightly pushy: explicitly list when to use it even without obvious keywords
- Hard limit: 1024 characters

---

## 4. Writing the Body

Keep under 500 lines. Recommended sections:

### Gotchas (highest-value content)

Environment-specific facts that defy reasonable assumptions — not generic advice:

```markdown
## Gotchas
- The `users` table uses soft deletes. Always include `WHERE deleted_at IS NULL`.
- User ID is `user_id` in the database but `uid` in the auth service — same value.
- `/health` returns 200 even if DB is down. Use `/ready` for full health check.
```

Put this in `SKILL.md`, not a references file — the agent must read it before encountering the problem.

### Output Templates

More reliable than prose descriptions — agents pattern-match well against templates:

```markdown
## Output Format

Always use this structure:

# [Title]
## Summary
[one paragraph]
## Key Findings
- finding with data
## Recommendations
1. actionable step
```

Short templates → inline. Long templates → `assets/` with a clear pointer.

### Checklists for Multi-Step Workflows

```markdown
## Workflow
- [ ] Step 1: Analyze input (`scripts/analyze.py`)
- [ ] Step 2: Transform data
- [ ] Step 3: Validate output (`scripts/validate.py`)
- [ ] Step 4: Present results
```

### Calibrating Specificity

**Give freedom** when multiple approaches are valid — explain the *why* instead of mandating:

```markdown
## Code review
Check SQL queries for injection (use parameterized queries).
Verify auth on every endpoint.
Look for race conditions in concurrent paths.
```

**Be prescriptive** when fragile or when order matters:

```markdown
## Migration
Run exactly: `python scripts/migrate.py --verify --backup`
Do not modify the command or add flags.
```

### Progressive Disclosure (for large skills)

Tell the agent *when* to load each file — don't just say "see references/":

```markdown
If the API returns a non-200 status, read `references/api-errors.md`.
For output format templates, read `assets/report-template.md`.
```

---

## 5. Validation Checklist

Before finishing, verify:

- [ ] `name` matches the directory name exactly
- [ ] `name` uses only `a-z`, `0-9`, `-`; no leading/trailing/consecutive hyphens
- [ ] `description` is ≤ 1024 characters and says WHEN to use the skill
- [ ] `SKILL.md` body is under 500 lines
- [ ] All file references use relative paths from the skill root
- [ ] No sensitive data or credentials in skill files

---

## 6. Evaluating Skill Quality (optional but recommended)

Once the skill is working, use evals to verify it works reliably.

### Test Case Structure

Store in `evals/evals.json` inside the skill directory:

```json
{
  "skill_name": "my-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "Realistic user message with file paths, context, specific details...",
      "expected_output": "Description of what success looks like",
      "files": ["evals/files/input.csv"],
      "assertions": [
        "The output includes a chart image file",
        "Both axes are labeled",
        "The report includes at least 3 recommendations"
      ]
    }
  ]
}
```

**Good assertions:** objectively verifiable — file exists, valid JSON, labeled axes, count ≥ N.
**Weak assertions:** "The output is good" (too vague), exact phrase matching (too brittle).

### Eval Workspace Structure

```
my-skill-workspace/
└── iteration-1/
    ├── eval-case-name/
    │   ├── with_skill/outputs/
    │   ├── with_skill/timing.json    ← { total_tokens, duration_ms }
    │   ├── with_skill/grading.json
    │   └── without_skill/outputs/   ← baseline (no skill)
    └── benchmark.json
```

### Benchmark JSON

```json
{
  "run_summary": {
    "with_skill":    { "pass_rate": { "mean": 0.83 }, "tokens": { "mean": 3800 } },
    "without_skill": { "pass_rate": { "mean": 0.33 }, "tokens": { "mean": 2100 } },
    "delta":         { "pass_rate": 0.50, "tokens": 1700 }
  }
}
```

`delta` = what the skill costs (time, tokens) vs. what it buys (pass rate).

### Iteration Loop

1. Run all evals with skill + baseline
2. Grade assertions → `grading.json` per run
3. Human review: record specific, actionable feedback per eval
4. Identify patterns:
   - Always pass both configs → not discriminating, remove/replace
   - Always fail both → broken assertion, fix it
   - Pass with skill, fail without → where skill adds value
5. Improve `SKILL.md` based on signals, rerun → `iteration-2/`
6. Repeat until satisfied or no meaningful improvement

---

## 7. Optimizing the Description (after skill works)

The `description` field determines triggering. Test and improve it systematically.

### Create 20 Trigger Eval Queries

```json
[
  { "query": "Realistic user prompt with context, file paths, personal detail...", "should_trigger": true },
  { "query": "Near-miss: shares keywords but actually needs something different", "should_trigger": false }
]
```

**Should-trigger (8-10):** vary phrasing (formal/casual/typos), explicitness (names domain vs. describes need), complexity (single-step vs. multi-step).

**Should-not-trigger (8-10):** near-misses are most valuable. "Write a fibonacci function" is useless as a negative — no keyword overlap, tests nothing. Better: a query that shares keywords but needs a different tool.

### Optimization Loop

1. Run each query 3× and compute trigger rate (fraction of runs where skill was invoked)
2. Split queries: 60% train / 40% validation (proportional mix of +/-)
3. Use **train set failures** to guide revisions:
   - Should-trigger failing → description too narrow → broaden
   - Should-not-trigger triggering → description too broad → add exclusions
4. Don't add specific keywords from failed queries (overfitting) — address the general category
5. Select best iteration by **validation pass rate**, not train pass rate
6. Update `description` in `SKILL.md`; verify ≤ 1024 characters

### Before/After Example

```yaml
# Before — too vague
description: Process CSV files.

# After — specific + broad triggers
description: >
  Analyze CSV and tabular data files — compute summary statistics,
  add derived columns, generate charts, and clean messy data. Use this
  skill when the user has a CSV, TSV, or Excel file and wants to
  explore, transform, or visualize the data, even if they don't
  explicitly mention "CSV" or "analysis."
```
