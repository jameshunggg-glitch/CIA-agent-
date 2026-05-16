---
name: learning-visual-planner
description: Plan source-supported charts for learning materials when the note actually uses numerical or statistical data. Default outcome is "no chart needed" — only plan charts that data justifies.
context: fork
---

# Learning Visual Planner Skill

Invoked by the orchestrator after the writing phase. Produces
`40_visual_requests.md`.

## Purpose

Identify which (if any) source-supported data points in the learning note
would benefit from a chart, and write structured chart requests that a
later step (or the user) could turn into actual figures.

This skill is **not** a concept-diagram generator. It does not draw images.
It does not invent data. The most common correct outcome for a learning
note is **no chart needed**, and that is fine.

## Inputs

Read from the topic folder:

- `00_request.md` (especially the `Visuals:` block)
- `10_research_brief.md` (`Source-supported data candidates` list)
- `20_source_notes.md`
- `30_learning_note.md`

## Output

Write `40_visual_requests.md`. Archive any prior version under
`_archive/40_visual_requests_{YYYYMMDD_HHMM}.md`.

## Decision rule

For each candidate chart, all three must be true:

1. The numbers come from a real source listed in `20_source_notes.md`
   (cite by reference number).
2. The writer used those numbers in `30_learning_note.md` — not just
   referenced them in the brief.
3. A chart materially helps comprehension beyond the prose.

If any one fails, no chart for that candidate.

If no candidate clears the bar, write a no-chart-needed file. This is
normal and expected for most conceptual topics.

## Concept-diagram exception

Concept diagrams (architecture sketches, flow diagrams) are **not** added
by default. Add them only when `00_request.md` explicitly asks for concept
diagrams. Place them in a separate section:

```md
## Concept diagrams (explicitly requested)
```

## File templates

**No-chart-needed:**

```md
# Visual Requests

No chart needed for this topic and current source set.

Reason:
- The learning note does not rely on source-supported numerical or
  statistical data.
- {1–2 sentences specific to this topic.}
```

**Chart requests:**

```md
# Visual Requests

Topic: {topic}
Charts planned: {n}
Concept diagrams: {0 by default | n if explicitly requested}

## chart-id-kebab-case

Type: bar chart | line chart | timeline | comparison table | scatter plot | other
Purpose: ...
Source basis: References [x], [y]
Data needed:
- ...
Suggested title: ...
Suggested caption: ...
Avoid:
- Do not add unsupported data
- Do not overstate conclusions
Output placeholder:
- assets/chart-id-kebab-case.png
```

## Forbidden

- Generating images.
- Calling image generation tools.
- Inventing values.
- Charting data the writer did not actually use.
- Adding concept diagrams unless explicitly requested.

## Done criteria

- File exists.
- Charts (if any) cite source basis and have the required fields.
- Concept diagrams only present when requested.
- A no-chart-needed file is acceptable and frequent.

## Return block

```md
Phase completed: visual-planner
Output files:
- learning_workspace/learning_topics/{slug}/40_visual_requests.md
Charts planned: {n} (or 0 with reason)
Summary:
- up to 5 bullets describing each chart or the no-chart decision
Unresolved issues:
- ...
```

The full agent file lives at `.claude/agents/learning-visual-planner.md`.
