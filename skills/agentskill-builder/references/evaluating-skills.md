# Evaluating Skill Output Quality

> Source: https://agentskills.io/skill-creation/evaluating-skills

How to test whether your skill produces good outputs using eval-driven iteration.

## Designing Test Cases

A test case has three parts:
- **Prompt**: a realistic user message
- **Expected output**: human-readable description of what success looks like
- **Input files** (optional): files the skill needs

Store in `evals/evals.json` inside the skill directory:

```json
{
  "skill_name": "csv-analyzer",
  "evals": [
    {
      "id": 1,
      "prompt": "I have a CSV of monthly sales data in data/sales_2025.csv. Can you find the top 3 months by revenue and make a bar chart?",
      "expected_output": "A bar chart image showing the top 3 months by revenue, with labeled axes and values.",
      "files": ["evals/files/sales_2025.csv"]
    }
  ]
}
```

**Tips for good test prompts:**
- Start with 2-3 cases. Expand after first results.
- Vary phrasings: casual ("hey can you clean up this csv") and precise ("parse the CSV at data/input.csv...")
- Cover edge cases: malformed input, ambiguous instructions, boundary conditions
- Use realistic context: file paths, column names, personal context

Don't add assertions yet — just prompts and expected outputs. Add assertions after seeing first results.

## Running Evals

Run each test case twice: **with skill** and **without skill** (baseline).

### Workspace Structure

```
skill-name/
├── SKILL.md
└── evals/
    └── evals.json
skill-name-workspace/
└── iteration-1/
    ├── eval-top-months-chart/
    │   ├── with_skill/
    │   │   ├── outputs/       # Files produced
    │   │   ├── timing.json
    │   │   └── grading.json
    │   └── without_skill/
    │       ├── outputs/
    │       ├── timing.json
    │       └── grading.json
    └── benchmark.json
```

### Run Instructions (per eval)

**With-skill run:**
```
Execute this task:
- Skill path: /path/to/skill
- Task: <eval prompt>
- Input files: <files if any>
- Save outputs to: workspace/iteration-1/eval-<name>/with_skill/outputs/
```

**Baseline run:** same prompt, no skill path, save to `without_skill/outputs/`.

**Improving existing skill:** snapshot old version first (`cp -r <skill-path> <workspace>/skill-snapshot/`), use snapshot as baseline, save to `old_skill/outputs/`.

### Capturing Timing Data

Record immediately when each run completes:

```json
{
  "total_tokens": 84852,
  "duration_ms": 23332
}
```

## Writing Assertions

Add after seeing first outputs. Assertions are verifiable statements about what the output should contain.

**Good assertions:**
- `"The output file is valid JSON"` — programmatically verifiable
- `"The bar chart has labeled axes"` — specific and observable
- `"The report includes at least 3 recommendations"` — countable

**Weak assertions:**
- `"The output is good"` — too vague
- `"Uses exactly the phrase 'Total Revenue: $X'"` — too brittle

Reserve assertions for things that can be checked objectively. Style, visual design, "feels right" → better caught during human review.

Add to `evals/evals.json`:

```json
{
  "id": 1,
  "prompt": "...",
  "expected_output": "...",
  "files": [...],
  "assertions": [
    "The output includes a bar chart image file",
    "The chart shows exactly 3 months",
    "Both axes are labeled",
    "The chart title or caption mentions revenue"
  ]
}
```

## Grading Outputs

Evaluate each assertion against actual outputs. Record PASS or FAIL with specific evidence.

```json
{
  "assertion_results": [
    {
      "text": "The output includes a bar chart image file",
      "passed": true,
      "evidence": "Found chart.png (45KB) in outputs directory"
    },
    {
      "text": "Both axes are labeled",
      "passed": false,
      "evidence": "Y-axis is labeled 'Revenue ($)' but X-axis has no label"
    }
  ],
  "summary": {
    "passed": 3,
    "failed": 1,
    "total": 4,
    "pass_rate": 0.75
  }
}
```

**Grading principles:**
- Require concrete evidence for a PASS. Don't give benefit of the doubt.
- Review assertions themselves during grading — fix ones that are too easy, too hard, or unverifiable.

> **Blind comparison (optional):** Present both outputs to an LLM judge without revealing which came from which version. Scores holistic qualities free from bias. Complements assertion grading.

## Aggregating Results

Compute summary statistics and save to `benchmark.json`:

```json
{
  "run_summary": {
    "with_skill": {
      "pass_rate": { "mean": 0.83, "stddev": 0.06 },
      "time_seconds": { "mean": 45.0, "stddev": 12.0 },
      "tokens": { "mean": 3800, "stddev": 400 }
    },
    "without_skill": {
      "pass_rate": { "mean": 0.33, "stddev": 0.10 },
      "time_seconds": { "mean": 32.0, "stddev": 8.0 },
      "tokens": { "mean": 2100, "stddev": 300 }
    },
    "delta": {
      "pass_rate": 0.50,
      "time_seconds": 13.0,
      "tokens": 1700
    }
  }
}
```

`delta` = what the skill costs (time, tokens) vs. what it buys (pass rate). A +50% pass rate for +13 seconds is likely worth it. +2% for 2× tokens probably isn't.

## Analyzing Patterns

After computing benchmarks:

- **Always pass in both configs** → not discriminating, remove or replace these assertions
- **Always fail in both configs** → broken assertion, too hard test, or wrong thing being checked
- **Pass with skill, fail without** → where the skill adds value — understand *why*
- **High stddev (inconsistent)** → flaky eval or ambiguous instructions — add examples or tighten guidance
- **Time/token outliers** → read the execution transcript to find the bottleneck

## Human Review

Assertion grading only checks what you thought to write assertions for. Human review catches:
- Technically correct but misses the point
- Issues hard to express as pass/fail
- Unexpected problems

Record specific, actionable feedback per eval:

```json
{
  "eval-top-months-chart": "The chart is missing axis labels and months are alphabetical, not chronological.",
  "eval-clean-missing-emails": ""
}
```

Empty feedback = output looked fine. Focus improvements on evals with specific complaints.

## Iterating on the Skill

Three signal sources after grading:
1. **Failed assertions** → specific gaps in the skill
2. **Human feedback** → broader quality issues
3. **Execution transcripts** → *why* things went wrong

Give all three + current `SKILL.md` to an LLM and ask it to propose improvements. When prompting:

- **Generalize from feedback** — fix underlying issues broadly, not narrow patches for specific examples
- **Keep the skill lean** — fewer, better instructions often beat exhaustive rules
- **Explain the why** — reasoning-based instructions work better than rigid mandates
- **Bundle repeated work** — if every run writes the same helper script, bundle it in `scripts/`

### The Loop

1. Propose improvements based on eval signals
2. Apply changes to `SKILL.md`
3. Rerun all test cases → new `iteration-<N+1>/` directory
4. Grade and aggregate new results
5. Human review
6. Repeat until: satisfied, feedback consistently empty, or no meaningful improvement
