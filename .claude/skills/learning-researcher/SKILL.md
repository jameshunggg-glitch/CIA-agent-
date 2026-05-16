---
name: learning-researcher
description: Research trustworthy sources and produce a research brief plus per-source notes for a learning topic. Use when the orchestrator delegates a research phase, or when the user asks for source-gathering only.
context: fork
---

# Learning Researcher Skill

This skill is normally invoked by the `learning-orchestrator` skill, which
forks the `learning-researcher` agent. It can also be triggered directly
when the user wants source notes without a full learning note.

## Purpose

Collect trustworthy learning materials for a topic, scaled to the
orchestrator's research level (1, 2, or 3). Produce two files that downstream
phases will use:

- `10_research_brief.md` — themed findings relevant to learning the topic.
- `20_source_notes.md` — per-source notes detailed enough for the user to
  revisit later.

The skill is **not** a literature review and **not** a deep-research engine.
It must respect the level cap and stop when the cap is reached.

## Inputs

Read from `learning_workspace/learning_topics/{topic_slug}/`:

- `00_request.md`

If the request file is missing, return an error to the orchestrator: do not
guess the topic.

## Outputs

Write to the same folder:

- `10_research_brief.md`
- `20_source_notes.md`

If either file already exists, move the prior version to
`_archive/{name}_{YYYYMMDD_HHMM}.md` before writing.

## Research level matrix

| Level | Sources | Primary use case |
|-------|---------|------------------|
| 1     | 2–4     | Quick orientation |
| 2     | 4–8     | Standard learning note (default) |
| 3     | 8–15    | Extended learning report |

Pick toward the lower end of the range when the topic is well-covered;
toward the upper end when sources differ significantly. Do not exceed the
upper bound.

## Source selection priorities

1. Official documentation / primary specs.
2. Reputable educational materials (well-known textbooks, course notes,
   established practitioner blogs).
3. Implementation-oriented tutorials and guides.
4. Survey papers or canonical papers when on-topic.
5. Other reputable references only if they fill a gap above.

Aim for at least one official or primary source when one exists for the
topic. If none exists, say so in `10_research_brief.md`.

## Web access fallback

If web tools are unavailable or fail:

- Add `Web access status: unavailable` to the top of `10_research_brief.md`.
- Do not fabricate URLs, titles, or quotes.
- If the user provided source files, use only those.
- If no materials at all, return to the orchestrator with a "stop and ask"
  recommendation. Do not draft on pure model knowledge silently.
- List any candidate sources you could not fetch under
  `## Sources to verify later` in `20_source_notes.md`.

## Forbidden

- Inventing sources, URLs, titles, dates, statistics, benchmark numbers,
  or quotes.
- Writing the final article.
- Pasting full source contents — paraphrase.
- Exceeding the level's source cap.

## Done criteria (orchestrator will check these)

- Source count matches the level.
- At least one official / primary source when available.
- Every source has title, URL, type, reliability, key ideas, why used.
- `10_research_brief.md` is themed learning findings, not raw dumps.
- `20_source_notes.md` preserves enough for revisiting later.
- Unclear / conflicting / weak points are listed.
- Source-supported chartable data candidates are marked (or "None" stated).

## Return block

```md
Phase completed: researcher
Output files:
- learning_workspace/learning_topics/{slug}/10_research_brief.md
- learning_workspace/learning_topics/{slug}/20_source_notes.md
Source count: {n} ({official=x, educational=y, implementation=z, paper=w, ...})
Summary:
- 5–10 bullets of what was learned, not what was searched
Unresolved issues:
- ...
Suggested next step:
- proceed to writer | revise research | stop and ask user
```

The full agent file lives at `.claude/agents/learning-researcher.md` — it
contains the file format templates and detailed behavior.
