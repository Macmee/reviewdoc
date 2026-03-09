---
name: reviewdoc
description: Reviews a document for quality issues including wordiness, information overload, correctness, em-dashes, stale references, structure, and hedge words. Use when the user asks to review, audit, or check a document for quality.
argument-hint: "[filepath]"
disable-model-invocation: true
---

Review a document for quality issues. The file to review is: $ARGUMENTS

## Rules

- Do NOT apply any changes. Review only.
- Show tables even if a check finds zero issues (note "No issues found").
- Keep proposed fixes concise.
- Be blunt. The point is to catch problems, not to be encouraging.

## Table Format

Each check returns a markdown table:

**Location** | **Current Text** | **Proposed Fix** | **Reason**

Location: line number or section name. Quote short snippets; truncate with ....

## Execution

Run all 7 checks below in **parallel**. Each reads `$ARGUMENTS` and returns the table above.

## Check 1: Wordiness

Flag:

- Sentences that say the same thing twice in different words
- Filler phrases: "This was necessary because", "The goal is to", "It is important to note that", "In order to", "As mentioned above"
- Over-explanation where the reader already has enough context
- First sentences of sections that restate the heading

## Check 2: Information Overload

Flag:

- The same concept repeated across different sections
- Detail level wrong for the document's audience
- Bullet lists that read like a git log or changelog dump
- Sections that could be collapsed or merged

## Check 3: Correctness and Inflated Language

Flag:

- Claims that are too good to be true ("everything just works", "zero configuration needed")
- Superlatives with no evidence ("incredibly powerful", "blazing fast", "best-in-class")
- Adjective and adverb bloat ("extremely powerful and highly flexible")
- Weasel words ("significantly", "dramatically", "seamlessly") used without data
- Presenting planned work as if it is already done
- Misrepresenting scope or impact
- Anything that makes a skeptical colleague raise an eyebrow

## Check 4: Em-Dash Check

Find every em-dash (U+2014). AI text overuses these.

For each, propose a replacement (comma, period, parentheses, or colon), whichever reads most naturally.

## Check 5: Stale References and Examples

Flag:

- URLs that are broken or moved
- Hardcoded version numbers that are stale
- Dates that have passed
- Tools, services, or features that have been renamed or deprecated
- TODO, FIXME, TBD, or placeholder text left in
- Code snippets with deprecated syntax or flags
- CLI output that does not match actual output
- Examples that contradict instructions elsewhere in the document

## Check 6: Structure and Flow

Flag:

- Sections in illogical order (e.g. setup instructions after usage examples)
- Orphan sections that don't connect to anything around them
- Missing transitions between topics
- Inconsistent heading style (mixing "How to X" with "X Configuration" with "About X")
- Sections that belong somewhere else in the doc
- Places where the assumed reader changes mid-section

## Check 7: Passive Voice and Hedge Words

Flag:

- Passive voice where active is clearer ("the configuration is loaded by the system" vs "the system loads the configuration")
- Hedge words and non-committal phrasing: "should", "might", "probably", "in most cases", "can"/"could" where "does" is accurate

## Compiling the Report

After all 7 return, assemble the report: one heading per check with its table, then the summary table and score.

### Summary Table

| Check                       | Issues Found |
|-----------------------------|-------------|
| Wordiness                   | N           |
| Information Overload        | N           |
| Correctness / Inflation     | N           |
| Em-Dashes                   | N           |
| Stale References & Examples | N           |
| Structure and Flow          | N           |
| Passive Voice / Hedges      | N           |
| **Total**                   | **N**       |

### Document Health: X/10

[1-2 sentence assessment. Be direct.]

**Scoring guide:**
- 9-10: A few minor nits at most. Solid.
- 6-8: Several issues worth fixing before sharing.
- 3-5: Needs a real editing pass.
- 1-2: Substantial rewrite needed.
