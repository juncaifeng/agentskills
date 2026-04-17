# Best Practices for Skill Creators

> Source: https://agentskills.io/skill-creation/best-practices

## Start from Real Expertise

Don't ask an LLM to generate a skill without domain-specific context. Generic skills produce vague procedures ("handle errors appropriately," "follow best practices"). Effective skills are grounded in real expertise.

### Extract from a Hands-on Task

Complete a real task, then extract the reusable pattern. Pay attention to:
- **Steps that worked** — the sequence that led to success
- **Corrections you made** — where you steered the agent's approach
- **Input/output formats** — what data looked like going in and out
- **Context you provided** — project-specific facts the agent didn't know

### Synthesize from Existing Artifacts

Good source material for synthesis:
- Internal documentation, runbooks, and style guides
- API specifications, schemas, and configuration files
- Code review comments and issue trackers
- Version control history, especially patches and fixes
- Real-world failure cases and their resolutions

## Refine with Real Execution

First drafts need refinement. Run the skill, then feed all results back into the creation process.

> Read agent execution traces, not just final outputs. Wasted steps usually trace back to: instructions too vague, instructions that don't apply to the current task, or too many options without a clear default.

## Spending Context Wisely

### Add What the Agent Lacks, Omit What It Knows

Focus on project-specific conventions, domain-specific procedures, non-obvious edge cases, and particular tools/APIs. Don't explain what a PDF is or how HTTP works.

```markdown
<!-- Too verbose -->
## Extract PDF text
PDF (Portable Document Format) files are a common file format...
To extract text from a PDF, you'll need to use a library...

<!-- Better -->
## Extract PDF text
Use pdfplumber for text extraction.
For scanned documents, fall back to pdf2image with pytesseract.
```

Ask about each piece of content: "Would the agent get this wrong without this instruction?" If no, cut it.

### Design Coherent Units

Skills scoped too narrowly force multiple skills to load for one task. Skills scoped too broadly become hard to activate precisely.

A skill for querying a database and formatting results may be one coherent unit.
A skill that also covers database administration is probably trying to do too much.

### Aim for Moderate Detail

Overly comprehensive skills hurt more than they help. Concise, stepwise guidance with a working example outperforms exhaustive documentation.

### Structure Large Skills with Progressive Disclosure

Keep `SKILL.md` under 500 lines. Move detailed reference material to `references/`.

Tell the agent *when* to load each file:

```markdown
Read `references/api-errors.md` if the API returns a non-200 status code.
```

This beats a generic "see references/ for details."

## Calibrating Control

### Match Specificity to Fragility

**Give the agent freedom** when multiple approaches are valid and the task tolerates variation. Explain *why* rather than writing rigid directives:

```markdown
## Code review process
1. Check all database queries for SQL injection (use parameterized queries)
2. Verify authentication checks on every endpoint
3. Look for race conditions in concurrent code paths
4. Confirm error messages don't leak internal details
```

**Be prescriptive** when operations are fragile, consistency matters, or a specific sequence must be followed:

```markdown
## Database migration
Run exactly this sequence:
```bash
python scripts/migrate.py --verify --backup
```
Do not modify the command or add additional flags.
```

### Provide Defaults, Not Menus

```markdown
<!-- Too many options -->
You can use pypdf, pdfplumber, PyMuPDF, or pdf2image...

<!-- Clear default with escape hatch -->
Use pdfplumber for text extraction:
import pdfplumber

For scanned PDFs requiring OCR, use pdf2image with pytesseract instead.
```

### Favor Procedures Over Declarations

Teach the agent *how to approach* a class of problems, not *what to produce* for a specific instance:

```markdown
<!-- Specific answer — only useful once -->
Join the orders table to customers on customer_id, filter where region = 'EMEA'...

<!-- Reusable method — works for any query -->
1. Read the schema from references/schema.yaml to find relevant tables
2. Join tables using the _id foreign key convention
3. Apply filters from the user's request as WHERE clauses
4. Aggregate numeric columns and format as a markdown table
```

## Patterns for Effective Instructions

### Gotchas Sections

The highest-value content in many skills is a list of gotchas — environment-specific facts that defy reasonable assumptions:

```markdown
## Gotchas

- The `users` table uses soft deletes. Always include `WHERE deleted_at IS NULL`.
- User ID is `user_id` in the database, `uid` in auth service, `accountId` in billing.
  All three refer to the same value.
- The `/health` endpoint returns 200 even if the database connection is down.
  Use `/ready` to check full service health.
```

Keep gotchas in `SKILL.md` — not a reference file — so the agent reads them before encountering the problem.

> When an agent makes a mistake you have to correct, add the correction to the gotchas section. This is one of the most direct ways to improve a skill iteratively.

### Templates for Output Format

Templates are more reliable than prose descriptions because agents pattern-match well against concrete structures:

```markdown
## Report structure

Use this template:

# [Analysis Title]

## Executive summary
[One-paragraph overview]

## Key findings
- Finding 1 with supporting data
- Finding 2 with supporting data

## Recommendations
1. Specific actionable recommendation
2. Specific actionable recommendation
```

Short templates → inline in `SKILL.md`.
Long templates → store in `assets/` and reference from `SKILL.md`.

### Checklists for Multi-Step Workflows

```markdown
## Form processing workflow

- [ ] Step 1: Analyze the form (`scripts/analyze_form.py`)
- [ ] Step 2: Create field mapping (edit `fields.json`)
- [ ] Step 3: Validate mapping (`scripts/validate_fields.py`)
- [ ] Step 4: Fill the form (`scripts/fill_form.py`)
- [ ] Step 5: Verify output (`scripts/verify_output.py`)
```

### Validation Loops

```markdown
## Editing workflow

1. Make your edits
2. Run validation: `python scripts/validate.py output/`
3. If validation fails:
   - Review the error message
   - Fix the issues
   - Run validation again
4. Only proceed when validation passes
```

### Plan-Validate-Execute (for Batch/Destructive Operations)

```markdown
## PDF form filling

1. Extract fields: `python scripts/analyze_form.py input.pdf` → `form_fields.json`
2. Create `field_values.json` mapping each field name to its value
3. Validate: `python scripts/validate_fields.py form_fields.json field_values.json`
4. If validation fails, revise and re-validate
5. Fill: `python scripts/fill_form.py input.pdf field_values.json output.pdf`
```

The key ingredient is step 3: a validation script that checks the plan against the source of truth.

### Bundling Reusable Scripts

If agents independently reinvent the same logic across test cases — building the same chart, parsing the same format — write it once in `scripts/` and tell the skill to use it.
