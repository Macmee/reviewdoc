# /reviewdoc

A Claude Code skill that reviews documents for quality issues. Runs 7 parallel checks and produces a scored report.

## Checks

1. **Wordiness** - filler, redundancy, over-explanation
2. **Information Overload** - repetition, wrong detail level, mergeable sections
3. **Correctness & Inflated Language** - false claims, superlatives, weasel words
4. **Em-Dash Check** - flags every em-dash
5. **Stale References & Examples** - broken URLs, outdated versions, deprecated syntax
6. **Structure & Flow** - ordering, orphan sections, audience shifts
7. **Passive Voice & Hedge Words** - passive constructions, hedge words

## Install & Usage

```bash
# Per-project
mkdir -p .claude/skills/reviewdoc
cp .claude/skills/reviewdoc/SKILL.md /path/to/your/project/.claude/skills/reviewdoc/SKILL.md

# Or globally
mkdir -p ~/.claude/skills/reviewdoc
cp .claude/skills/reviewdoc/SKILL.md ~/.claude/skills/reviewdoc/SKILL.md
```

Then in Claude Code:

```
/reviewdoc path/to/document.md
```

Returns a per-check table, summary table, and health score out of 10. Does not modify the file.

## Output Example

```
### Document Health: 7/10

| Check                       | Issues Found |
|-----------------------------|-------------|
| Wordiness                   | 6           |
| Information Overload        | 2           |
| Correctness / Inflation     | 1           |
| ...                         | ...         |
| **Total**                   | **17**      |
```
