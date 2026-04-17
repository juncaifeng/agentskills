# Optimizing Skill Descriptions

> Source: https://agentskills.io/skill-creation/optimizing-descriptions

The `description` field is the primary mechanism agents use to decide whether to load a skill.
An under-specified description → skill won't trigger when it should.
An over-broad description → skill triggers when it shouldn't.

## How Skill Triggering Works

At startup, agents load only the `name` and `description` of each skill. When a user's task matches a description, the agent loads the full `SKILL.md`.

Key nuance: **agents only consult skills for tasks that require knowledge or capabilities beyond what they can handle alone.** Simple one-step requests like "read this PDF" may not trigger a PDF skill, because the agent can handle it with basic tools. Specialized knowledge — an unfamiliar API, a domain-specific workflow, an uncommon format — is where description quality makes the difference.

## Writing Effective Descriptions

- **Use imperative phrasing.** "Use this skill when..." not "This skill does..."
- **Focus on user intent, not implementation.** Match what the user is trying to achieve.
- **Be pushy about triggers.** Explicitly list contexts including cases where the user doesn't name the domain: "even if they don't explicitly mention 'CSV' or 'analysis.'"
- **Keep it concise.** A few sentences to a short paragraph. Hard limit: 1024 characters.

## Designing Trigger Eval Queries

Create ~20 queries labeled `should_trigger: true` or `false`:

```json
[
  { "query": "I've got a spreadsheet in ~/data/q4_results.xlsx with revenue in col C...", "should_trigger": true },
  { "query": "whats the quickest way to convert this json file to yaml", "should_trigger": false }
]
```

### Should-Trigger Queries (8-10)

Vary along these axes:
- **Phrasing**: formal, casual, abbreviations, typos
- **Explicitness**: some name the domain directly, others describe the need without naming it
- **Detail**: mix terse prompts with context-heavy ones
- **Complexity**: single-step alongside multi-step workflows

Most valuable: queries where the skill would help but the connection isn't obvious from the query alone.

### Should-Not-Trigger Queries (8-10)

Most valuable: **near-misses** — queries sharing keywords but needing something different.

Bad negatives (too easy):
- "Write a fibonacci function" (no keyword overlap)
- "What's the weather today?"

Good negatives (near-misses):
- "I need to update the formulas in my Excel budget spreadsheet" — shares "spreadsheet" concept but needs Excel editing, not CSV analysis
- "can you write a python script that reads a csv and uploads each row to postgres" — involves CSV, but the task is database ETL

### Query Realism Tips

Include:
- File paths (`~/Downloads/report_final_v2.xlsx`)
- Personal context ("my manager asked me to...")
- Specific details (column names, company names, data values)
- Casual language, abbreviations, occasional typos

## Testing Triggering

Run each query through the agent with the skill installed. Check whether the agent loaded the skill's `SKILL.md`. A query passes if:
- `should_trigger: true` and skill was invoked
- `should_trigger: false` and skill was not invoked

### Multiple Runs

Model behavior is nondeterministic. Run each query 3+ times and compute a **trigger rate**.
- Should-trigger passes: trigger rate ≥ 0.5
- Should-not-trigger passes: trigger rate < 0.5

## Avoiding Overfitting: Train/Validation Splits

Split your query set:
- **Train (~60%)**: use to identify failures and guide improvements
- **Validation (~40%)**: set aside, only use to check whether improvements generalize

Keep both sets with proportional mix of should-trigger / should-not-trigger.

## The Optimization Loop

1. **Evaluate** on both train and validation sets
2. **Identify failures** in the **train set** only:
   - Should-trigger failing → description too narrow → broaden scope
   - Should-not-trigger false-triggering → description too broad → add specificity about what the skill does *not* do
3. **Revise the description:**
   - Avoid adding specific keywords from failed queries (overfitting)
   - Find the general category those queries represent and address that
   - If stuck after several iterations, try a structurally different framing
   - Keep under 1024 characters
4. **Repeat** steps 1-3 until train queries pass or no meaningful improvement
5. **Select best iteration** by validation pass rate (not train pass rate)

Five iterations is usually enough.

## Applying the Result

1. Update the `description` field in `SKILL.md` frontmatter
2. Verify ≤ 1024 characters
3. Verify it triggers: try a few prompts manually
4. For rigorous check: write 5-10 fresh queries (never used in optimization) and run them

### Before/After Example

```yaml
# Before
description: Process CSV files.

# After
description: >
  Analyze CSV and tabular data files — compute summary statistics,
  add derived columns, generate charts, and clean messy data. Use this
  skill when the user has a CSV, TSV, or Excel file and wants to
  explore, transform, or visualize the data, even if they don't
  explicitly mention "CSV" or "analysis."
```

The improved description is:
- More specific about what it does (summary stats, derived columns, charts, cleaning)
- Broader about when it applies (CSV, TSV, Excel; even without explicit keywords)
