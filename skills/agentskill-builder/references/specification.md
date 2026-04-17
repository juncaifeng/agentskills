# Agent Skills Specification

> Source: https://agentskills.io — Full format specification

## Directory Structure

A skill is a directory containing, at minimum, a `SKILL.md` file:

```
skill-name/
├── SKILL.md          # Required: metadata + instructions
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
├── assets/           # Optional: templates, resources
└── ...               # Any additional files or directories
```

## `SKILL.md` Format

The `SKILL.md` file must contain YAML frontmatter followed by Markdown content.

### Frontmatter Fields

| Field           | Required | Constraints |
| --------------- | -------- | ----------- |
| `name`          | Yes      | Max 64 chars. Lowercase letters, numbers, hyphens only. Must not start or end with a hyphen. |
| `description`   | Yes      | Max 1024 chars. Non-empty. Describes what the skill does and when to use it. |
| `license`       | No       | License name or reference to a bundled license file. |
| `compatibility` | No       | Max 500 chars. Environment requirements (product, system packages, network access, etc.). |
| `metadata`      | No       | Arbitrary key-value mapping for additional metadata. |
| `allowed-tools` | No       | Space-separated string of pre-approved tools. (Experimental) |

### `name` Field Rules

- Must be 1–64 characters
- May only contain `a-z`, `0-9`, and `-`
- Must not start or end with `-`
- Must not contain `--`
- **Must match the parent directory name**

Valid examples:
```yaml
name: pdf-processing
name: data-analysis
name: code-review
```

Invalid examples:
```yaml
name: PDF-Processing   # uppercase not allowed
name: -pdf             # cannot start with hyphen
name: pdf--processing  # consecutive hyphens not allowed
```

### `description` Field Rules

- Must be 1–1024 characters
- Should describe both **what** the skill does and **when** to use it
- Should include specific keywords that help agents identify relevant tasks

Good example:
```yaml
description: Extracts text and tables from PDF files, fills PDF forms, and merges multiple PDFs.
  Use when working with PDF documents or when the user mentions PDFs, forms, or document extraction.
```

Poor example:
```yaml
description: Helps with PDFs.
```

### `compatibility` Field

Only include if your skill has specific environment requirements:

```yaml
compatibility: Requires git, docker, jq, and access to the internet
compatibility: Requires Python 3.14+ and uv
compatibility: Designed for Claude Code (or similar products)
```

### `metadata` Field

```yaml
metadata:
  author: example-org
  version: "1.0"
```

### `allowed-tools` Field (Experimental)

```yaml
allowed-tools: Bash(git:*) Bash(jq:*) Read
```

### Body Content

The Markdown body after the frontmatter contains skill instructions. No format restrictions.

Recommended sections:
- Step-by-step instructions
- Examples of inputs and outputs
- Common edge cases

Keep under 500 lines. Split longer content into referenced files.

## Optional Directories

### `scripts/`

Contains executable code that agents can run. Scripts should:
- Be self-contained or clearly document dependencies
- Include helpful error messages
- Handle edge cases gracefully

### `references/`

Contains additional documentation agents read on demand:
- `REFERENCE.md` — Detailed technical reference
- `FORMS.md` — Form templates or structured data formats
- Domain-specific files (`finance.md`, `legal.md`, etc.)

Keep individual reference files focused. Agents load these on demand.

### `assets/`

Contains static resources:
- Templates (document templates, configuration templates)
- Images (diagrams, examples)
- Data files (lookup tables, schemas)

## Progressive Disclosure

Skills are structured for efficient context use:

1. **Metadata** (~100 tokens): `name` and `description` loaded at startup for all skills
2. **Instructions** (< 5000 tokens recommended): Full `SKILL.md` body loaded when skill activates
3. **Resources** (as needed): Files in `scripts/`, `references/`, or `assets/` loaded only when required

Keep `SKILL.md` under 500 lines. Move detailed reference material to separate files.

## File References

Use relative paths from the skill root:

```markdown
See [the reference guide](references/REFERENCE.md) for details.

Run the extraction script:
scripts/extract.py
```

Keep file references one level deep from `SKILL.md`. Avoid deeply nested reference chains.
